# Car-Black-Box

This project is a password-protected vehicle monitoring and event logging system built using the PIC18F4580 microcontroller. It is programmed in Embedded C and uses ADC, I2C, EEPROM and RTC to monitor vehicle parameters, display information and store important events.

## About the project

In a vehicle, it is important to monitor parameters like speed and gear and maintain a record of important events. I developed this project to understand how an embedded system can monitor vehicle-related information and store event data for future reference.

The system provides a password-protected interface through which users can access and manage the stored logs.

## How it works

- **Speed Monitoring:** A potentiometer provides an analog input, and the ADC converts it into a digital value representing vehicle speed.
- **Dashboard Display:** The PIC18F4580 processes the input and displays speed, gear and time on a 16×2 LCD.
- **User Input:** A matrix keypad is used for password entry, gear input and menu navigation.
- **Time Management:** The RTC provides the current date and time.
- **Event Logging:** Whenever an important event occurs, the microcontroller stores the event details along with speed and time in EEPROM.
- **Log Management:** Users can log in using a password to view, clear and download stored event logs.

## What I used

- PIC18F4580 microcontroller
- Embedded C
- ADC (Analog-to-Digital Converter)
- I2C communication
- EEPROM for event storage
- RTC (Real-Time Clock)
- 16×2 Character LCD
- Matrix Keypad
- UART communication
- MPLAB X IDE with XC8 compiler

## Project structure

The project is organized into separate modules based on their functionality:

- `main.c` – Main program execution
- `adc.c` – Reads analog speed input
- `clcd.c` – Controls LCD display
- `keypad.c` – Handles keypad input
- `i2c.c` – Handles I2C communication
- `eeprom.c` – Stores and reads event logs
- `rtc.c` – Handles date and time
- `uart.c` – Handles serial communication

## Running it

1. Open the Car Black Box project in MPLAB X IDE.
2. Build the project using the XC8 compiler.
3. Generate the HEX file.
4. Program the HEX file onto the PIC18F4580 microcontroller.
5. Connect the required hardware modules and power ON the system.
6. Enter the password and use the dashboard menu.

## What I learned

Working on this project helped me understand PIC18F4580 programming, ADC interfacing, I2C communication, EEPROM data storage, RTC interfacing and keypad/LCD interfacing. I also gained practical experience in developing a modular embedded application and debugging hardware peripherals.

## Author

**Vaibhavi Patil**
