# Automatic Sheet Alignment, Skew Compensation and Thickness Measurement System

\<p align="center">   \<b>An ESP32-Based Industrial Automation System for CNC/VMC Machines\</b> \</p>

---

## 1. Project Overview

The **Automatic Sheet Alignment, Skew Compensation and Thickness Measurement System** is an industrial automation project designed to improve the accuracy and efficiency of sheet positioning in CNC/VMC machining operations.

In conventional machining processes, sheet materials are manually positioned and aligned before machining. Improper positioning, angular misalignment and variations in sheet thickness can result in machining errors, material wastage and increased production time.

This project proposes an automated sensor-based solution using an ESP32 microcontroller, touch probes, inductive proximity sensors and an LVDT displacement sensor.

The system detects sheet reference positions, calculates angular misalignment, measures sheet thickness and determines the coordinate corrections required for accurate machining.

## 2. Problem Statement

In CNC/VMC machining, improper sheet placement and angular misalignment can affect machining accuracy.

Conventional manual alignment methods have several limitations:

- Manual positioning requires additional setup time.
- Angular misalignment may cause machining errors.
- Manual thickness measurement can introduce human errors.
- Repeated measurements reduce production efficiency.
- Incorrect positioning can increase material wastage.

An automated system is therefore required to detect sheet positions, measure thickness and calculate alignment corrections before machining.

## 3. Project Objectives

- Develop an automated sheet-position detection system.
- Detect sheet edges and reference positions using sensors.
- Calculate angular misalignment (skew angle).
- Measure sheet thickness using an LVDT sensor.
- Process sensor readings using an ESP32 microcontroller.
- Calculate coordinate corrections through mathematical algorithms.
- Establish communication with compatible CNC controllers.
- Reduce manual intervention and improve machining consistency.

## 4. Proposed System

The proposed system integrates multiple sensors with an ESP32 controller.

### Main Functional Units

1. **Sheet Detection:** Inductive proximity sensors identify the presence of metallic sheets.
2. **Edge Detection:** Touch probes identify sheet edges and reference positions.
3. **Thickness Measurement:** An LVDT displacement sensor measures thickness using a calibrated mechanical arrangement.
4. **Data Processing:** ESP32 collects and processes sensor measurements.
5. **Skew Calculation:** The controller calculates angular deviation using measured reference coordinates.
6. **Coordinate Compensation:** A coordinate transformation algorithm determines the corrected machining coordinates.
7. **CNC Communication:** Correction information can be transferred to a compatible CNC controller through an appropriate communication interface.

## 5. System Block Diagram

```text
              METAL SHEET
                   |
                   v
       +-----------------------+
       |    SENSOR SYSTEM      |
       |                       |
       |  Touch Probe Sensors  |
       |  Inductive Sensors    |
       |  LVDT Sensor          |
       +-----------------------+
                   |
                   v
       +-----------------------+
       | SIGNAL CONDITIONING   |
       | AND SENSOR INTERFACE  |
       +-----------------------+
                   |
                   v
       +-----------------------+
       |    ESP32 CONTROLLER   |
       |                       |
       | Sensor Data Reading  |
       | Position Calculation|
       | Skew Calculation     |
       | Thickness Processing |
       +-----------------------+
                   |
          +--------+--------+
          |                 |
          v                 v
 +----------------+  +----------------+
 | OLED / LCD     |  | RS485 Interface |
 | Display        |  | CNC Controller |
 +----------------+  +----------------+
                            |
                            v
                   +----------------+
                   | CNC / VMC      |
                   | MACHINING      |
                   +----------------+
```

## 6. Hardware Requirements

| Component                   | Purpose                            |
| --------------------------- | ---------------------------------- |
| ESP32 Microcontroller       | Main processing and control unit   |
| Touch Probe Sensors         | Sheet edge and reference detection |
| Inductive Proximity Sensors | Metallic sheet detection           |
| LVDT Displacement Sensor    | Sheet thickness measurement        |
| LVDT Signal Conditioner     | Sensor signal processing           |
| OLED / LCD Display          | Display measurement values         |
| RS485 Module                | Industrial communication           |
| Voltage Regulators          | Required operating voltages        |
| PCB Control Board           | Hardware integration               |

### Controller Selection: ESP32

The ESP32 is selected because it provides:

- Digital input/output interfaces.
- ADC interfaces for suitable analog signal acquisition.
- SPI and I2C communication.
- UART communication.
- Sufficient processing capability for coordinate calculations.
- Flexible embedded programming support.

## 7. Working Principle

### Step 1: Sheet Placement

The metal sheet is placed on the CNC/VMC machine bed.

### Step 2: Sheet Detection

Inductive proximity sensors detect the presence of the sheet.

### Step 3: Reference Edge Detection

Touch probes detect the sheet edges and reference positions along the X and Y directions.

### Step 4: Position Measurement

The ESP32 collects multiple position measurements from the sensor system.

### Step 5: Skew Angle Calculation

The controller calculates the angular deviation of the sheet relative to the machine coordinate axes.

### Step 6: Thickness Measurement

The LVDT sensor measures displacement through a suitable mechanical arrangement. After calibration and signal processing, the displacement measurement is converted into sheet thickness.

### Step 7: Coordinate Compensation

The ESP32 calculates the required coordinate transformation based on the measured skew angle.

### Step 8: CNC Communication

The calculated correction values can be sent to a compatible CNC controller using a supported communication protocol.

## 8. Mathematical Calculation

### A. Skew Angle Calculation

The angular deviation can be calculated using two reference points.

Let:

- Point A = (X₁, Y₁)
- Point B = (X₂, Y₂)

The skew angle is:

[
\theta = \tan^{-1}\left(\frac{Y_2-Y_1}{X_2-X_1}\right)
]

**Example:**

Point A = (100, 50)

Point B = (500, 71)

[
\theta = \tan^{-1}\left(\frac{71-50}{500-100}\right)
]

[
\theta \approx 3^\circ
]

The measured sheet is approximately 3 degrees misaligned relative to the reference axis.

For improved reliability, multiple edge measurements can be used to estimate the reference line and reduce measurement noise.

### B. Coordinate Transformation

The coordinate transformation equations are:

[
X' = X\cos\theta-Y\sin\theta
]

[
Y' = X\sin\theta+Y\cos\theta
]

These equations are used to transform coordinates between rotated and reference coordinate systems.

The correct transformation direction must be selected according to the CNC controller's coordinate convention.

### C. Thickness Measurement

The LVDT measures linear displacement.

The measured displacement is converted into thickness using a calibrated relationship:

[
T = T_0 + K(V-V_0)
]

Where:

- T = Measured thickness
- T₀ = Reference thickness
- K = Calibrated conversion factor
- V = Measured conditioned sensor output
- V₀ = Reference sensor output

The actual calibration equation depends on the selected LVDT and signal conditioner.

## 9. Software Requirements

| Software / Technology     | Application                               |
| ------------------------- | ----------------------------------------- |
| Arduino IDE               | ESP32 programming                         |
| Embedded C / C++          | Sensor interfacing and control            |
| Python                    | Optional measurement analysis and testing |
| PCB Design Software       | Circuit and PCB development               |
| Coordinate Transformation | Skew compensation calculations            |
| UART / RS485              | CNC communication                         |

## 10. PCB Design and Hardware Integration

A dedicated PCB is proposed to integrate the ESP32 controller and sensor interfaces.

The PCB design should include:

- ESP32 controller connections.
- Industrial sensor input interfaces.
- LVDT signal-conditioning interface.
- Display interface.
- RS485 communication interface.
- Regulated power supply.
- Protection and isolation where required.
- Programming and debugging connections.

**Note:** The PCB must be designed according to the actual sensor specifications, supply requirements and CNC interface. Industrial 24 V signals must not be connected directly to ESP32 GPIO pins.

## 11. Applications

- CNC sheet metal cutting machines.
- VMC machining operations.
- Automated manufacturing industries.
- Industrial sheet alignment systems.
- Precision metal fabrication.
- Thickness measurement systems.
- Industrial positioning and measurement applications.

## 12. Advantages

- Reduces manual sheet alignment.
- Detects angular misalignment.
- Automates thickness measurement.
- Improves positioning consistency.
- Reduces setup time.
- Helps minimize machining errors.
- Reduces material wastage.
- Supports industrial automation.

## 13. Limitations and Considerations

- Sensor accuracy depends on calibration and mechanical arrangement.
- LVDT signal conditioning must match the selected sensor.
- Touch probe repeatability must be verified.
- CNC communication depends on the controller's supported protocol.
- Coordinate compensation requires compatible CNC software or work-coordinate functionality.
- Actual performance must be validated through prototype testing.

The system must not bypass CNC safety interlocks or machine protection systems.

## 14. Future Enhancements

- Automatic physical sheet positioning using a mechanical alignment mechanism.
- Integration with different CNC controller models.
- Improved measurement accuracy through advanced calibration.
- Real-time monitoring and data logging.
- Industrial HMI integration.
- Wireless monitoring and reporting.
- Production data analysis and predictive maintenance.

## 15. Expected Outcomes

The proposed system is expected to:

- Automatically detect sheet reference positions.
- Calculate sheet angular misalignment.
- Measure sheet thickness.
- Determine coordinate compensation values.
- Reduce manual alignment requirements.
- Improve machining setup consistency.

The accuracy and performance will be determined through prototype testing.

## 16. Project Development Status

**Current Stage:** Prototype Design and Development

The project involves sensor selection, PCB development, ESP32 programming, signal conditioning, mathematical algorithm implementation and CNC communication testing.

Final performance specifications will be established after hardware integration and calibration.

## 17. Repository Structure

```text
Automatic-Sheet-Alignment/
│
├── README.md
│
├── PCB/
│   └── Gerber_Files.zip
│
├── Hardware/
│   ├── Circuit_Diagram/
│   └── Component_Details/
│
├── Software/
│   ├── ESP32_Code/
│   └── Algorithms/
│
├── Documentation/
│   └── Project_Report.pdf
│
└── Images/
    ├── Block_Diagram.png
    ├── PCB_Layout.png
    └── Prototype.jpg
```

## 18. Conclusion

The Automatic Sheet Alignment, Skew Compensation and Thickness Measurement System proposes a sensor-based approach to improve sheet positioning and measurement in CNC/VMC machining operations.

By integrating touch probes, inductive proximity sensors, an LVDT displacement sensor and an ESP32 microcontroller, the system aims to automate reference detection, thickness measurement and skew compensation calculations.

This project demonstrates the application of embedded systems, industrial sensors, electronic circuit design and coordinate transformation algorithms in modern manufacturing automation.

---

**Project Domain:** Electrical and Electronics Engineering | Embedded Systems | Industrial Automation

**Project Title:** Automatic Sheet Alignment, Skew Compensation and Thickness Measurement System

**Controller:** ESP32

**Primary Technologies:** Embedded C/C++, Industrial Sensors, LVDT, RS485 and Coordinate Transformation

**Project Status:** Prototype Development
