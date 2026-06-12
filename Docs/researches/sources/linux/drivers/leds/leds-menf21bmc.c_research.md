# Research: sources/linux/drivers/leds/leds-menf21bmc.c

## Purpose
This file implements four LEDs exposed by the MEN 14F021P00 board management controller: status, hot-swap, user1, and user2. The LEDs are controlled by reading and writing a BMC I2C command byte.

## Important APIs/Data Structures
`struct menf21bmc_led` stores a LED class device, bit mask, name, and parent I2C client. The static `leds[]` array defines all four board LEDs. `menf21bmc_led_set()` serializes access with a global mutex, reads the current LED state byte, sets or clears the relevant bit, and writes it back.

## Control Flow
The platform driver probes under an I2C parent, assigns the parent client to each static LED object, initializes each class device with `brightness_set`, and registers all four managed LED devices. Brightness changes perform a read-modify-write of BMC command `0xA0`.

## Dependencies
The driver depends on a platform child whose parent is an I2C client, SMBus byte-data operations, the LED class API, and a global mutex for register serialization.

## Integration Points
The platform alias is `menf21bmc_led`. User space sees fixed LED names under the LED class. Hardware integration is via the parent BMC I2C command protocol rather than DT child data.

## Risks
The static `leds[]` array means state is global across any possible device instances. Write errors are ignored in `menf21bmc_led_set()`, and read errors only abort silently. Because brightness_set is nonblocking and returns void, user space cannot observe I2C failures directly.

## Test/Build Signals
Build signals include I2C and platform LED support. Runtime signals include the probe info message, four registered LED class devices, and observable bit changes in BMC command `0xA0` when toggling each LED.
