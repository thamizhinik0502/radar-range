# radar-range

Aim:

To implement and analyze the Radar Range Equation using SCILAB and determine the variation of received power and transmitted power with radar range

EQUIPMENTS REQUIRED:

• Computer with i3 Processor

• SCI LAB

THEORY:

Radar Range Equation is used to determine the maximum range at which a radar system can detect a target. It relates the transmitted power, antenna gain, wavelength, radar cross section of the target, and the minimum detectable power at the receiver.

The maximum radar range is given by:

Rmax = [ (Pt G² λ² σ) / ((4π)³ Pmin) ]^(1/4)

where,

Pt = Transmitted power (W) G = Antenna gain λ = Wavelength (m) σ = Radar cross section (m²) Pmin = Minimum detectable power (W) Rmax = Maximum radar range (m)

The radar range equation shows that the maximum detection range increases with transmitted power, antenna gain, wavelength, and target radar cross section. It decreases as the minimum detectable power increases.

Thus, the radar range equation is used to analyze the performance and detection capability of a radar system.

ALGORITHM:

Start the program.

Define the speed of light (c) and operating frequency (f).

Calculate the wavelength using: λ = c/f

Specify the antenna gain and radar cross section.

Define the transmitted power and minimum detectable power.

Compute the maximum radar range using the radar range equation.

Calculate the received power corresponding to different radar ranges.

Calculate the required transmitted power for different radar ranges.

Convert the power values into dBm.

Plot received power versus radar range.

Plot required transmitted power versus radar range.

Analyze the radar performance characteristics.

Stop the program.

PROGRAM :
```
clear;
clc;

c = 3e8;
f = 3e9;

lambda = c/f;

Gr_dB = 30;
Gr = 10^(Gr_dB/10);

sigma = 1;

Pt_fixed = 1000;
Pr_min = 1e-12;

R = 1000:500:100000;

num1 = Pt_fixed * (Gr^2) * (lambda^2) * sigma;
den1 = ((4 * %pi)^3) * (R.^4);

Pr = num1 ./ den1;
Pr_dBm = 10 * log10(Pr / 1e-3);

num2 = Pr_min * ((4 * %pi)^3) * (R.^4);
den2 = (Gr^2) * (lambda^2) * sigma;

Pt_req = num2 ./ den2;
Pt_req_dBm = 10 * log10(Pt_req);

subplot(2,1,1);
plot(R/1000, Pr_dBm);
xtitle("Received Power vs Radar Range", ...
       "Range (km)", ...
       "Received Power (dBm)");

subplot(2,1,2);
plot(R/1000, Pt_req_dBm);
xtitle("Required Transmitted Power vs Radar Range", ...
       "Range (km)", ...
grid();
```
TABULATION:
<img width="1600" height="876" alt="image" src="https://github.com/user-attachments/assets/2efcd915-aabc-4e8a-a0f0-962e2a57f214" />
OUTPUT :

<img width="1920" height="1140" alt="image" src="https://github.com/user-attachments/assets/a93866cd-b639-4a8b-9a36-f6208ebddc30" />

RESULT:

Thus, the radar range equation is implemented using SCILAB and the radar range characteristics are obtained and verified.
