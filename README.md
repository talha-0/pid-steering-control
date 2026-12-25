# PID steering control on a circular track

Project page (videos, charts and results): https://talha-0.github.io/pid-steering-control/

A simulated car has to follow a circle of radius 50. We tried four steering controllers on it (P, PI, PD and PID), let an algorithm called twiddle pick the gains for each one, and compared how far each car ended up from the track. Then we made the car 10 times faster to see what breaks.

Everything is in one notebook: `pid_steering_control.ipynb`.

## Credit

This was a group lab for a graduate course at Hofstra University (CSC 144V). I did it with two classmates, so it is team work, not a solo project.

The lab is built on starter code that comes from Udacity's "AI for Robotics" course material (the PID control lesson and the racetrack control problem). The robot simulation class (the bicycle motion model in `move()`), the basic control loop in `run()` and the twiddle tuning idea are all from that starter code. The first three code cells of the notebook are the starter programs, kept for reference and not changed by us.

What our group added, in the cells marked "Lab 2 solution":

- a new `cte()` (cross track error) for a circular track instead of the starter's oval racetrack
- a new start position, plus a speed and a time step `dt` in `run()`
- a `dp` argument in `twiddle()` so it can tune only some of the gains (that is how one function gives P, PI, PD and PID)
- the experiments, the plots and the explanations of the results

## Results

The car starts on the track at (0, 50) heading north. Each run is 2000 steps and the average error is the mean squared distance from the track over the last 1000 steps. These are the numbers printed in the notebook (run on Google Colab), at speed 1.0:

| Controller | Kp | Kd | Ki | Average error |
|---|---|---|---|---|
| P | 4.168 | 0 | 0 | 316.5 |
| PI | 3.774 | 0 | 0.404 | 196.8 |
| PD | 9.357 | 7.529 | 0 | 0.00165 |
| PID | 1.130 | 12.123 | 0.117 | 5.6e-29 (zero up to rounding) |

![Paths of the four controllers](images/controllers.png)

The chart above was redrawn from the notebook's simulation and gains so that all four paths sit side by side. The light blue line is the track and the red line is the car. The P path is not point for point the same as the P plot inside the notebook, because that run is unstable and tiny rounding differences between machines change the exact loops (see the note on repeatability below). The four separate plots from the original run are in the notebook.

**P and PI lose the track.** Steering changes the heading and the heading changes the position, so a controller that only looks at the current error always arrives at the line pointing the wrong way and overshoots. The steering ends up stuck at its 45 degree limit almost all the time (about 99% of the steps for P and 100% for PI with the gains above), and the car just drives in small loops of radius about 20, which is the tightest turn it can make. With PI the integral term keeps growing and holds the steering at the limit, so the car circles one small loop.

**PD follows the track but with a small constant offset.** The D term stops the overshoot. But to stay on a circle the car needs a constant steering angle of atan(20 / 50) = 0.381 rad (car length 20, radius 50). Once the car has settled the D term is zero, so the only thing left to produce that angle is Kp times the error. That means the error cannot be zero. We predicted the offset as 0.381 / 9.357 = 0.041, which squared is 0.00165, and the measured error was 0.00165.

**PID removes the offset.** The integral term builds up until it supplies the steering angle by itself, so the error goes to zero (5.6e-29 is floating point rounding).

### 10 times the speed

With the speed set to 10 and the time step left at 1.0, the car moves 10 units between steering updates. Twiddle still finds PID gains, but the average error is 22.6 and the car wobbles around the track:

![PID at speed 10 with time step 1.0](images/speed10_dt1.png)

With the time step cut to 0.1 the car again moves 1 unit per update, the same as in the first experiment, and the error is back to about zero (4.7e-29):

![PID at speed 10 with time step 0.1](images/speed10_dt0.1.png)

Both of these plots are the notebook's own output. The blue circle is the track and the red points are the car's last 1000 steps. In the second plot the car is on the track the whole way, so the blue line is hidden under the red one.

## Why it matters

PID is the idea behind cruise control, drone stabilization and thermostats: measure how far you are from the target, and correct using the error now (P), how fast it is changing (D) and how much of it has built up over time (I). The lab shows what each term is for. Without D the car overshoots, and without I it cannot hold a steady turn exactly. The speed test shows the other half: the faster the system moves, the more often the controller has to update. A controller that worked fine at speed 1 failed at speed 10 until it was allowed to update 10 times as often.

## How to reproduce

Packages imported by the notebook: `matplotlib` (the solution cells), `numpy` (only the first starter cell) and `python-docx` (only the cell that builds the report file). `math` and `random` are from the standard library.

**In Colab**

1. Go to https://colab.research.google.com, choose File > Upload notebook and pick `pid_steering_control.ipynb`.
2. Run the cell that starts with `Lab 2 solution: shared code` first. It prints `Shared code loaded.`
3. Run the `Task 1` cell. It draws four plots and prints the summary table.
4. Run the `Task 2` cell. It draws two plots for speed 10.

The three starter cells above the solution do not need to be run. The last two code cells build a Word report and a zip under `/content` and download it. They only work in Colab and are not needed for the results.

**Locally**

```
git clone https://github.com/talha-0/pid-steering-control.git
cd pid-steering-control
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt jupyter
jupyter notebook pid_steering_control.ipynb
```

Then run the same three cells (shared code, Task 1, Task 2). They take a few seconds.

**Expected output**

On Colab the Task 1 cell should end with:

```
P    Kp=4.1684  Kd=0.0000  Ki=0.0000  avg error=316.5
PI   Kp=3.7741  Kd=0.0000  Ki=0.4045  avg error=196.8
PD   Kp=9.3571  Kd=7.5290  Ki=0.0000  avg error=0.001651
PID  Kp=1.1301  Kd=12.1228  Ki=0.1170  avg error=5.589e-29
```

and the Task 2 cell should print an average error of 22.58 for `dt 1.00` and 4.65e-29 for `dt 0.10`.

About repeatability: there is no random noise in the simulation. The robot class calls `random.gauss`, but the noise settings are left at 0.0, so it returns the exact value every time and no seed is needed. Running the cells twice on the same machine gives the same numbers.

The numbers can change between machines, though. Twiddle compares errors and branches on the result, and the P and PI cars are in an unstable regime where a difference in the last digit of a sine or cosine grows over 2000 steps. On a Mac (Apple silicon, Python 3.9) the same code gave:

| Case | Kp | Kd | Ki | Average error |
|---|---|---|---|---|
| P | 0.104 | 0 | 0 | 239.0 |
| PI | 0.104 | 0 | 0.710 | 193.2 |
| PD | 9.312 | 7.460 | 0 | 0.00167 |
| PID | 1.365 | 15.089 | 0.077 | 5.8e-29 |
| PID, speed 10, dt 1.0 | 1.390 | 3.848 | 0.007 | 22.4 |
| PID, speed 10, dt 0.1 | 0.757 | 1.000 | 0.198 | 5.5e-29 |

So the gains and the P and PI errors differ, but the outcome is the same: P and PI lose the track, PD has a small offset that matches atan(20 / 50) / Kp, PID is at zero, and the speed 10 run needs the smaller time step.

## Limits

- This is a simple simulated car (a bicycle model with a steering limit), not a real vehicle. There is no noise, no steering drift, no delay in the actuator and no tire slip.
- The track is a single circle, so the steering angle the car needs never changes. A track with changing curvature would be harder.
- Twiddle is a local search that starts from all gains at zero. The gains it finds depend on the tolerance and the starting step sizes, and they are not the only gains that work.
- The error is measured only over the last 1000 steps, so it says how well the car holds the track once settled, not how quickly it gets there.
- The gains were tuned and tested on the same track, so nothing here says how they would do on a different one.
