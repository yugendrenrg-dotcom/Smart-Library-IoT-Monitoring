SMART LIBRARY IoT DASHBOARD - IMPORT GUIDE

1. Extract the SmartLibrary-IoT.zip file to a folder.
2. Open Eclipse.
3. Select File > Import.
4. Select Maven > Existing Maven Projects > Next.
5. Browse to the extracted SmartLibrary-IoT folder.
6. Select the pom.xml and click Finish.
7. Wait for Maven to download dependencies. Internet access is required for the first build.
8. In Eclipse, right-click the project > Run As > Spring Boot App.
   If that option is unavailable, use Run As > Maven build... and enter:
       spring-boot:run
9. Open:
       http://localhost:8080

ESP32 CONNECTION
- The default serial port is COM3.
- Baud rate is 115200.
- Close Arduino IDE Serial Monitor before connecting from Java.
- Dashboard attempts to connect to COM3 automatically when it opens.
- The Connect COM3 button can retry the connection.
- If Windows assigns a different COM port, edit:
       src/main/resources/application.properties
  Change app.serial.port=COM3 to the actual port.

REQUIRED SERIAL FORMAT
The ESP32 must send one line per reading, ending with a newline:
TEMP:28.5,HUM:61.2,IR1:0,IR2:1

IR logic used by this project:
- 0 / LOW = DETECTED
- 1 / HIGH = CLEAR

NO DEMO DATA
The dashboard intentionally shows -- until it receives a valid real sensor line.
If the ESP32 is unplugged, it will not invent temperature or humidity readings.

HARDWARE SKETCH
The Arduino sketch is in:
    hardware/esp32_smart_library.ino

Arduino IDE libraries required for the included sketch:
- DHT sensor library (Adafruit)
- Adafruit Unified Sensor (dependency of DHT library)

The included sketch uses an active buzzer on GPIO 25. If your buzzer is not connected,
do not connect that pin to anything. Verify your buzzer type and wiring before use.
The temperature alarm starts at 35 C and clears at or below 33 C.
Movement causes one short beep when detection first starts.
These are example project alert thresholds, not certified safety limits.

IMPORTANT
The included Java dashboard is a local USB-serial dashboard. A cloud-hosted server
cannot read an ESP32 plugged into your personal laptop through USB. Remote hosting
requires sending ESP32 readings over Wi-Fi to an internet-accessible backend.
