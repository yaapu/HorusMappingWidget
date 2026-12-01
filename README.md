If you like this project support it!

[![donate](https://user-images.githubusercontent.com/30294218/61724877-16fa7a80-ad6f-11e9-80de-9771e0b820ae.png)](https://paypal.me/yaapu)

# please read the [wiki](https://github.com/yaapu/HorusMappingWidget/wiki)

# Yaapu OpenTX/EdgeTX Mapping Widget

**Check the [releases](https://github.com/yaapu/HorusMappingWidget/releases) section for latest versions**

Supports OpenTX 2.3 and EdgeTX 2.11 or later

Offline GPS Mapping Widget for:
-  800x480 Color LCD Radios such as Radiomaster TX16s MK3
-  480x272  Color LCD Radios such as Radiomaster TX16s MK2, FrSky Horus X10 and X12, Jumper T16, FlySky PL18
-  480x320  Color LCD Radios such as Jumper T15
-  320x480  Color LCD Radios such as FlySky NV14 and EL18
-  320x240  Color LCD Radios such as FlySky PA01

It supports iNAV, Betaflight, Crossfire and whatever FC, firmware or Telemetry Device (like a Frsky or iBus GPS) that can send GPS info to OpenTX/EdgeTX

800x480 Resolution (Radiomaster TX16s MK3)

<img width="800" height="480" alt="screenshot_tx16smk3_26-04-24_13-23-34" src="https://github.com/user-attachments/assets/a6687295-5589-4b92-9fa4-31e5c30d39b2" />

<img width="800" height="480" alt="screenshot_tx16smk3_26-04-23_17-49-28" src="https://github.com/user-attachments/assets/7795ed9c-dfdd-4823-99c9-43bc2cb1e3fa" />

480x272 Resolution (Frsky Horus X10,X12, Radiomaster TX16s MK1 and MK2, Jumper T16, FlySky PL18)

<img width="480" height="272" alt="screenshot_tx16s_26-04-23_17-47-17" src="https://github.com/user-attachments/assets/48d1147a-066a-4b8d-90a7-fc03a86d3fe8" />

480x320 Resolution (Jumper T15)

<img width="480" height="320" alt="screenshot_t15_26-04-23_17-49-04" src="https://github.com/user-attachments/assets/26fffdf2-2d7a-40ea-bd37-046e1087aa82" />

320x480 Resolution (Flysky NV14 and EL18)

<img width="320" height="480" alt="screenshot_nv14_26-04-23_17-45-46" src="https://github.com/user-attachments/assets/eef2088e-c811-4cd1-a81a-85783904c8ed" />

320x240 Resolution (FlySky PA01)

<img width="320" height="240" alt="screenshot_pa01_26-04-23_17-43-19" src="https://github.com/user-attachments/assets/2646aaf2-b851-4047-9c15-6e342e9390f5" />


For basic functionality it only requires a **GPS sensor**.

![image](https://user-images.githubusercontent.com/30294218/76808657-b1209e80-67e8-11ea-812e-2f63521623d2.png)

![image](https://user-images.githubusercontent.com/30294218/204130882-d4f2a109-6764-4fd7-bc1c-ba05568e007c.png)


## User selected sensors

Up to 10 user selected sensor values can be displayed on screen
- horizontally, from left to right 1,2,3,4,5,6
- vertically from top to bottom 7,8,9,10

![image](https://user-images.githubusercontent.com/30294218/204130655-0e2aea9b-805f-4175-b272-dc1ded240c77.png)

![image](https://user-images.githubusercontent.com/30294218/204130724-367bbc8c-490a-4365-b270-f92f78e9caad.png)

![image](https://user-images.githubusercontent.com/30294218/204130835-7dd48f63-028f-4232-90af-2cbd58c47f69.png)

## Map controls and pilot position

On EdgeTX, open the widget in interactive full screen mode to use the radio's
rotary encoder. Turn right to zoom in and left to zoom out, one available
level per detent. The emulated wheel channel can still be used.

On radios that expose an internal GPS through `getTxGPS()`, a pilot icon
shows the radio's position within the map. A **?** over the icon marks
the last known pilot position after the radio loses its fix. The map centers on the pilot
until it has an aircraft GPS position. The aircraft home marker and trail
continue to use aircraft telemetry.

GMapCatcher prefers PNG tiles. If a PNG is missing or unreadable, the widget
tries a JPG with the same name, then the older packed JPG layout.

## Installation and configuration

For installation and configuration please check the [wiki](https://github.com/yaapu/HorusMappingWidget/wiki)
