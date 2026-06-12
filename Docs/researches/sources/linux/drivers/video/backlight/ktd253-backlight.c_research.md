# Research: sources/linux/drivers/video/backlight/ktd253-backlight.c

## Purpose
`ktd253-backlight.c` drives Kinetic KTD253 one-wire pulse-controlled backlights. It converts backlight brightness into ratio steps sent over a GPIO timing protocol.

## Important APIs/Data Structures
`struct ktd253_backlight` stores the control GPIO, current ratio, max ratio, and backlight pointer. Constants define allowed ratio range, default ratio, and pulse/off timing. `ktd253_backlight_ops` implements brightness update.

## Control Flow
Probe gets the GPIO, reads optional firmware brightness defaults, registers a raw backlight, initializes the chip to max ratio by holding the GPIO high, and applies brightness. Updates convert the requested brightness to KTD253 ratio steps; zero turns the GPIO off long enough to reset, while nonzero brightness emits step-down pulses from the current ratio to the target ratio.

## Dependencies
It depends on GPIO descriptors, firmware properties/device tree, delay helpers with nanosecond precision, platform devices, and the backlight core.

## Integration Points
Device tree compatible `kinetic,ktd253` binds the driver. The hardware interface is a single GPIO, so board polarity and timing must match the LED driver wiring.

## Risks
The one-wire protocol is stateful; missed pulses or timing jitter desynchronize cached ratio from hardware. The code must observe critical off timing to reset the chip. Brightness mapping is ratio-based rather than direct current readback.

## Test/Build Signals
Build requires GPIO and backlight support. Runtime signals include stable GPIO pulse timing, visible monotonic brightness changes, and correct reset to off at brightness zero.
