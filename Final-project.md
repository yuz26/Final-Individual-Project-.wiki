# Welcome to ECE 387
***
# Introduction of Snake game project on Arduino
***
In this project, I will detail all the materials and code needed to develop a Mythical Snake game in Arduino. What I want to do is create a snake on the screen, control the joystick to make it move, and keep getting bigger by eating and refresh the LCD with the new position.The game is based on a snake whose objective is to eat food that is randomly generated on the screen. As it feeds, the length will increase, making it more and more complicated.
***
# Necessary materials
•	Arduino board
•	8×8 LED matrix with the MAX7219 integrated circuit.
•	Joystick.
•	Breadboard.
•	Wire
***
•	8×8 LED matrix with the MAX7219 integrated circuit.

![c6290ba90e9ded5690e3b1dac7724c3](https://user-images.githubusercontent.com/60633755/168382374-9db663f0-efd4-4589-b8f8-2af033fbb7bd.png)

8x8 LED matrices are well known. They consist of 64 LEDs arranged in a square with 8 LEDs in each column. Controlling an 8x8 matrix means using 16 digital signals and constantly refreshing the image. That's why I will use the MAX7219 IC for this task.
***
•	Joystick.

![4747c293d2a95e48db099b337d7e54d](https://user-images.githubusercontent.com/60633755/168382747-3e429889-fe81-4179-976d-b77facc09737.png)

Joysticks are levers that rotate 360º that allow you to control a wide range of devices. It is used in many devices, especially game console controls. Control the snake we have built in a simple way.
***
# Circuit schematic

The joystick connections are GND to ground, VCC to 5V, VRx to analog pin A0 on the Arduino, and VRy to analog pin A1 on the board. For the matrix, we tie VCC to power, GND to ground, DIN to digital pin 11, CS to digital pin 10, and CLK to pin 13.

![b001732b9663596d858c608b3e9e9ef](https://user-images.githubusercontent.com/60633755/168385977-0c695a05-f3c5-47b9-a1ce-2fe6fe7082ca.png)

***
# How is it works?

![f80c424e0ebe9867a0c81ec7d29a1e0](https://user-images.githubusercontent.com/60633755/168386482-2ffefc36-d6f8-4c03-a4b8-167bcc6188a1.png)

We can observe that when we run the device, a new block will be randomly generated on the LCD, and we need to control our snake to keep eating this block. When the snake touch the block, it will become bigger. For example, at begin, your snake is 4 blocks, when you eat a block, your snake will grow up to 5 blocks.

