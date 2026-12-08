
<div align="center">

### Ultrasonic Distance Monitoring System

**Measure distance using HC-SR04 and STM32F103C8T6**

Built with Embedded C · STM32CubeIDE · HC-SR04

</div>



## 📌 Overview

**Ultrasonic Distance Monitoring System** is an embedded systems project developed using the STM32F103C8T6 Blue Pill microcontroller and HC-SR04 ultrasonic distance sensor.

The system measures the distance between the sensor and a nearby object using ultrasonic sound waves. The STM32 microcontroller processes the sensor's Echo signal and calculates the distance in centimeters.

This project demonstrates ultrasonic sensor interfacing, GPIO configuration, timer-based measurement, and embedded C programming.

## ⚡ How It Works

1. The STM32 generates a short trigger pulse for the HC-SR04 sensor.
2. The sensor transmits ultrasonic sound waves.
3. The sound waves reflect when they encounter an object.
4. The sensor generates an Echo signal based on the return time.
5. The STM32 measures the Echo pulse duration using TIM1.
6. The distance is calculated using the speed of sound.
7. The measurement process repeats continuously.

## 📏 Distance Measurement

The distance is calculated using:

**Distance = (Echo Time × Speed of Sound) / 2**

The division by two accounts for the sound travelling to the object and returning to the sensor.

The implementation calculates distance in centimeters using approximately 0.034 cm/µs for the speed of sound.

## 🔧 Hardware Components

| Component | Quantity |
|:---|:---:|
| STM32F103C8T6 Blue Pill | 1 |
| HC-SR04 Ultrasonic Sensor | 1 |
| Breadboard | 1 |
| Jumper Wires | As required |
| USB Cable / ST-LINK V2 | 1 |

## 🔌 Pin Connections

| HC-SR04 Pin | STM32 Pin |
|:---|:---:|
| TRIG | PA9 |
| ECHO | PA8 |
| VCC | 5V |
| GND | GND |

**Important:** The HC-SR04 Echo output is typically 5V. Use a suitable voltage divider or level shifter before connecting Echo to the STM32's 3.3V GPIO input.

## 💻 Software & Development Tools

| Software | Purpose |
|:---|:---|
| STM32CubeIDE | Embedded C development and debugging |
| STM32CubeMX | STM32 pin and peripheral configuration |
| ST-LINK Utility | Firmware programming and debugging support |
| Keil µVision 5 | Alternative ARM development environment |
| STM32 HAL Library | Hardware peripheral control |

### Official Software Downloads

- [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)
- [STM32CubeMX](https://www.st.com/en/development-tools/stm32cubemx.html)
- [ST-LINK Utility](https://www.st.com/en/development-tools/stsw-link004.html)
- [Keil MDK-ARM / µVision 5](https://www.keil.com/demo/eval/arm.html)

## ⚙️ STM32 Configuration

| Configuration | Setting |
|:---|:---|
| Microcontroller | STM32F103C8T6 |
| System Clock | 72 MHz |
| Timer | TIM1 |
| Clock Source | Internal Clock |
| Prescaler | 71 |
| Trigger Pin | PA9 – GPIO Output |
| Echo Pin | PA8 – GPIO Input |

**Timer configuration:** With a 72 MHz timer input clock and prescaler 71, TIM1 counts at approximately 1 MHz, giving a 1 µs timer resolution.

## 🛠️ Implementation

The firmware uses the STM32 HAL library and includes:

- GPIO-based trigger pulse generation.
- Echo signal monitoring.
- TIM1-based pulse duration measurement.
- Distance calculation in centimeters.
- Timeout handling to prevent indefinite waiting.
- Continuous distance measurement.

## 🚀 Getting Started

1. Install STM32CubeIDE and the required ST-LINK drivers.
2. Open the STM32CubeIDE project.
3. Configure the STM32F103C8T6 clock, GPIO pins, and TIM1.
4. Connect the HC-SR04 sensor according to the wiring table.
5. Ensure the Echo signal is safely level-shifted to 3.3V.
6. Build and compile the firmware.
7. Connect the Blue Pill using ST-LINK V2.
8. Flash the firmware and run the application.
9. Observe the calculated distance using the debugger or a suitable output interface.

## 🎯 Project Objectives

- Understand ultrasonic distance measurement.
- Interface HC-SR04 with an STM32 microcontroller.
- Learn timer-based pulse measurement.
- Implement GPIO input and output operations.
- Calculate distance using ultrasonic Echo duration.
- Develop practical embedded systems programming skills.

## 🔮 Future Improvements

- Integrate a 0.96-inch I2C OLED display.
- Display measured distance in real time.
- Add LED-based distance alerts.
- Implement object proximity detection.
- Add a buzzer for distance warnings.

## 📚 Reference & Acknowledgement

The sensor interfacing approach and STM32CubeIDE configuration are based on the educational tutorial by MicroPeta.

- [Original Tutorial – MicroPeta](https://www.micropeta.com/)
- [YouTube – Nizar Mohideen](https://www.youtube.com/@NizarMohideen/videos)

Credit is given to the original tutorial author for the referenced implementation.

