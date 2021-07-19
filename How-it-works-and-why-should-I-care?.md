## Why does this script exist and why you should care? 

First, we need to understand how the average joystick to key conversion works.  The average control when you say Pitch up on a joystick in a game that does not support controllers you get a flat keypress of say ’w’. So, no matter what angle that you press or pull back on the joystick you get a full value key press. 

## Now why does this matter? 

When you use a joystick or controller in a supported game the game translates the motion of the stick to a slower or faster motion in the direction of that control. 

This means compared to the above system you have no modulation or partial control of the motion in each axis.

## What does this script do?

It takes the position of the joystick or throttle and though calculations it creates a ‘percentage’ of throw in that direction. So, the script knows if you are at 50%, 20%, 88%, or 88.5% no matter what position I finds the throw value. 

Then the script does some ‘magic’. That magic is the Pulse Width Modulation (PWM). The simple form of PWM is for every time x some portion of that time will be on and the rest of the time it will be off. Hence the ‘pulse’ of PWM. 

## Why do I care about percentage and PWM?

When you know the percentage of throw in any direction, and you use PWM you can create a keypress that has a modulation wave to it. 
This is far from perfect and is not a permanent solution for any real game. But I play a lot of Early Access and Beta game for testing. And a large portion of the time they do not support anything other than keyboard and mice. Not all but most.

This script takes the percentage of throw/motion and creates a pulse that is 100ms long. So, at a 30% motion you get a 30ms keypress and 70ms of no keypress. So, you have a small amount of motion. But as you increase the motion/throw of that axis so does the ‘on’ part of the ‘pulse’.

## So how accurate is this process? Is it not the same as an controller support?

First, This is going to give a middle ground between just a flat key press and the game supported controller. It will be much closer to game supported controllers especially if you work with the axis curves and taylor them to your liking. But, the stock one should be good enough to get you flying quickly. 

While I wish this was a direct replacement for game support of controllers it just won’t be. The reason is that when most game developers put in controller support, they use some for of Direct X controller support. When they do that, you can use the joystick and throttles without having to rely on keyboard presses. Meaning you have more access to buttons that are not assigned to a ‘language’ used for communications. While you may not want to type in game while fighting. Having a Direct X supported controller means that you have more flexibility in your configuration. 

To tell you how many more functions you get access to is 128 DX devices. Your average keyboard with the number pad has 101 keys. So, with proper support for controllers is 229 devices. That is a ton. 
