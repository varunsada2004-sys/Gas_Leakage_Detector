# Gas_Leakage_Detector
Gas Leakage Detector Using Arduino

Build a simple and effective **gas leakage detector using Arduino** with MQ-5 sensor for LPG leak detection. This beginner-friendly project provides instant alerts with buzzer and LED indicators when gas is detected.

 Project Features
Real-time LPG gas detection using MQ-5 sensor
Dual alert system - buzzer and LED warnings
Digital threshold detection with adjustable sensitivity

 Components Required


 Circuit Connections


 Sensor Calibration

The MQ-5 gas sensor requires proper tuning:

-   Turn potentiometer clockwise in clean air until LED turns OFF
-   Bring gas source near sensor - LED should turn ON
-   Adjust sensitivity as needed for your environment


 How It Works

1.  MQ-5 sensor continuously monitors air for LPG/propane
2.  When gas detected, sensor digital output goes LOW
3.  Arduino activates buzzer and LED alerts instantly
4.  System resets automatically when gas clears


 Code Overview
// Pin definitions
const int gasSensorPin = A2;
const int ledPin = A1;
const int buzzerPin = A0;

// Main detection logic
if (digitalRead(gasSensorPin) == LOW) {
  digitalWrite(ledPin, HIGH);    // Turn on LED
  digitalWrite(buzzerPin, HIGH); // Sound alarm
}


 Troubleshooting

**No sensor response?**

-   Check 5V power to MQ-5
-   Verify pin connections match diagram
-   Allow 24+ hours sensor warm-up time

**False alarms?**

-   Adjust potentiometer sensitivity
-   Ensure stable power supply
-   Check for air currents
