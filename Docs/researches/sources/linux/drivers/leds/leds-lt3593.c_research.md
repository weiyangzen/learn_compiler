# Research: sources/linux/drivers/leds/leds-lt3593.c

## Purpose
This file implements a platform LED driver for Linear Technology LT3593 controllers. The LT3593 is controlled by a single GPIO pulse interface rather than a register bus, so brightness is encoded as a pulse count on the control pin.

## Important APIs/Data Structures
`struct lt3593_led_data` contains the LED class device and the `lltc,ctrl` GPIO descriptor. `lt3593_led_set()` maps LED class brightness into the LT3593 pulse protocol: zero drives the pin low, full brightness resets/sets the maximum current state, and intermediate brightness sends falling-edge pulses to reduce current level. `lt3593_led_probe()` validates the firmware-node layout and registers one LED class device.

## Control Flow
Probe requires exactly one LED sub-node, obtains the `lltc,ctrl` GPIO, reads optional `default-state`, sets the initial LED class brightness, and registers the LED with fwnode-backed naming. Brightness operations are blocking because they may sleep through GPIO operations and delays. Nonzero brightness computes `32 - value * 32 / 255` pulses and toggles the GPIO with microsecond delays.

## Dependencies
The driver depends on the platform bus, GPIO consumer API, LED class extended registration, device properties, firmware child nodes, and delay helpers. It matches compatible `"lltc,lt3593"`.

## Integration Points
Device tree must provide one child LED node and an `lltc,ctrl` GPIO on the parent. The LED class core invokes `brightness_set_blocking`. User-visible LED naming is derived from the child fwnode with `devicename` `lt3593`.

## Risks
The driver cannot read back hardware state and assumes pulses are delivered with sufficient timing accuracy. The control protocol is sensitive to GPIO latency and sleep behavior. Probe rejects devices with zero or more than one LED child node. A brightness value near full produces very few pulses, so rounding may reduce effective resolution.

## Test/Build Signals
Build signals include GPIO consumer and LED class registration support. Runtime validation includes successful probe with exactly one child node, visible LED class device, correct off behavior when brightness is zero, and observable current-step changes for intermediate brightness writes.
