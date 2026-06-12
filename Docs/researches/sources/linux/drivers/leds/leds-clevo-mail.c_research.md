# Research: sources/linux/drivers/leds/leds-clevo-mail.c

## Purpose
This legacy platform driver controls the mail LED on selected Clevo notebook models through i8042 keyboard-controller commands. It uses DMI detection to avoid running on unsupported systems.

## Important APIs/Data Structures
The file defines command constants for off, 1 Hz blink, and 0.5 Hz blink. A static `led_classdev` named `clevo::mail` supplies brightness and blink callbacks. A DMI match table lists known supported systems, and `nodetect` can bypass detection.

## Control Flow
Module init checks DMI unless `nodetect` is set, registers a platform driver/device, and probes once. Probe registers the LED class device. Brightness set sends the off command for `LED_OFF` or the 1 Hz blink command for nonzero brightness. Blink set maps requested delays to either off, 1 Hz, or 0.5 Hz, with default handling when no delay is specified. Exit unregisters the platform device and driver.

## Dependencies
It depends on DMI, platform devices, LED class, i8042 command helpers, and x86-style keyboard-controller I/O availability.

## Integration Points
The integration is model-specific through DMI and exposes a single LED class device. User space can drive it via brightness or blink trigger operations.

## Risks
Bypassing DMI can send i8042 commands to unsupported machines. Blink timing is limited to two hardware command modes. The static global classdev means only one instance is supported.

## Test/Build Signals
Build requires DMI, i8042, platform, and LED class support. Runtime signals are positive DMI match or explicit `nodetect`, successful LED registration, correct command selection for brightness/blink, and clean module unload.
