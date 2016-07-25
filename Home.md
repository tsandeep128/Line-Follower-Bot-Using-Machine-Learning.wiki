Welcome to the Line-Follower-Bot-Using-Machine-Learning wiki! 
 
### About 
This project is about making a Line Following Bot that uses Artificial Neural Networks to traverse a line. 
 
###PS2 directory 
This contains the files for configuring the PS2 controller. We are using PS2 controller as there is less Button Debouncing. 
We are interfacing the PS2 controller using AVR AtMega8. 

We transmit the button press input through USART. The AtMega8 uses the same USART header files as AtMega32. 
 
###LineSensorInput directory 
This contains the file for configuring the Line Sensor and get its inputs. 
We are using AtMega128 for this purpose. 
It also receives the data sent by the PS2 controller through USART. 
Now, both LineSensor data and PS2 controller data are collected and stored serially on a computer(through USART).  
This input serial data is fetched by MATLAB or OCTAVE and converted into text file.  
 

### What is to be done? 
This collected data is to be used to train a Neural Network that will guide the bot to traverse a line. 

