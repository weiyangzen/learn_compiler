# Research: sources/linux/drivers/video/backlight/ktd2801-backlight.c

## Purpose
`ktd2801-backlight.c` controls Kinetic KTD2801 backlights using the shared ExpressWire GPIO protocol. It exposes an 8-bit raw brightness interface.

## Important APIs/Data Structures
`struct ktd2801_backlight` stores an `expresswire_common_props` instance and the backlight device. `ktd2801_timing` defines the ExpressWire timing parameters. `ktd2801_backlight_ops` provides the update callback.

## Control Flow
Probe gets the control GPIO through ExpressWire setup, fills backlight properties with max 255 and default 100, registers the backlight, and applies the default level. Updates call `backlight_get_brightness()`: zero powers off the ExpressWire line, while nonzero brightness sends the brightness byte over ExpressWire and enables output.

## Dependencies
It depends on the ExpressWire library namespace, GPIO support hidden behind that library, firmware/device-tree matching, platform devices, and the backlight subsystem.

## Integration Points
The driver matches `kinetic,ktd2801`. It imports the `EXPRESSWIRE` namespace and delegates low-level signaling to the common ExpressWire helpers.

## Risks
The protocol is timing-sensitive and has no readback. Any ExpressWire setup or GPIO polarity mismatch prevents control. Because the driver is simple, diagnostic information for bad hardware timing is limited.

## Test/Build Signals
Build requires the ExpressWire helper library and backlight core. Runtime validation includes successful probe, no ExpressWire transfer errors, visible brightness response, and output off at brightness zero.
