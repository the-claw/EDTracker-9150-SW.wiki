This source is for an EDTracker-9150 (the magnetometer version) built without a PCB by sandwiching the MPU and Sparkfun Pro Micro together back-to-back, using some of the Pro Micro's digital I/O pins to power the MPU.

![MPU](http://baxpace.com/forumimages/IMG_1700.JPG)
![Pro Micro](http://baxpace.com/forumimages/IMG_1701.JPG)
_Note: in the second picture the GND pin to the right of RXI is not connected._

The button is also connected directly across pins 10 and 14. I find the button fairly useless with the magnetometer version so you could just leave it out.

The base version of the EDTracker sketch requires some minor mods to make this work. Interrupts must be configured on the TXO pin, which means using INT3 instead of INT6, and pins 5 and 4 must be set up as digital high and low outputs to provide power to the MPU.

The same mod should work with the 6150.