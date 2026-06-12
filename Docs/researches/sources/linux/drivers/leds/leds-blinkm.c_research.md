# Research: sources/linux/drivers/leds/leds-blinkm.c

## Purpose
This I2C driver supports ThingM BlinkM RGB modules. It exposes red, green, blue, and combined test/control behavior through LED class devices and driver sysfs hooks.

## Important APIs/Data Structures
`struct blinkm_led` represents a color channel with a `led_classdev`, channel id, and parent pointer. `struct blinkm_data` stores the I2C client, mutex, cached RGB values, registered LED channels, and command buffers. The driver uses BlinkM command bytes sent over I2C for immediate color and script operations.

## Control Flow
Probe verifies communication with the module, allocates driver data, initializes cached color state, registers color LED class devices, and creates auxiliary attributes. Brightness updates change one cached RGB component, then send the combined RGB command to hardware under the mutex. Test paths run simple command sequences to verify the device. Remove unregisters LEDs and attributes.

## Dependencies
It depends on I2C, LED class, mutexes, sysfs attributes, and the BlinkM command protocol.

## Integration Points
The driver can be matched by normal I2C device creation or address probing. User space controls individual RGB channels through `/sys/class/leds` and may use driver-specific sysfs operations for BlinkM behavior.

## Risks
Because hardware color is a combined RGB value, separate LED class writes must preserve cached components accurately. I2C failures can desynchronize cache and device state. Address probing at the normal BlinkM address can conflict if another device is present.

## Test/Build Signals
Build with I2C and LED class enabled. Runtime signals include successful probe/test command, creation of RGB LED devices, correct combined color output when changing one channel at a time, sysfs attribute behavior, and clean unregister on removal.
