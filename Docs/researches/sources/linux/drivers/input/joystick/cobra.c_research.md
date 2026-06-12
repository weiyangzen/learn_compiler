# Research: sources/linux/drivers/input/joystick/cobra.c

## Purpose
This gameport driver supports Creative Labs Blaster GamePad Cobra controllers. It reads a 36-bit proprietary packet for up to two pads on one gameport and reports digital X/Y axes plus a set of gamepad buttons.

## Important APIs/data structures
`struct cobra` stores the gameport, up to two input devices, existence bitmask, physical names, and read statistics. `cobra_btn[]` maps packet bits to Linux button codes. `cobra_read_packet()` is the central packet reader and resynchronizer.

## Control flow
`cobra_connect()` opens the gameport raw, performs an initial packet read, rejects devices with the extension bit set, sets a 20 ms poll handler, allocates one input device per detected pad, and registers them. `cobra_poll()` reads packets, verifies the detected pad mask is stable, reports directional axes and buttons, and syncs. Open/close start and stop gameport polling.

## Dependencies
The file depends on the legacy gameport bus, precise microsecond timing through `gameport_time()`, IRQ-disabled sampling, and input device registration.

## Integration points
The module registers a `gameport_driver` named `cobra`. Input devices use `BUS_GAMEPORT`, Creative vendor ID, product `0x0008`, and gameport-derived physical paths.

## Risks
The reader relies on bit rotation to locate a sync pattern; malformed streams can raise bad-read counts and suppress events. Extension-bit devices are deliberately rejected and only logged. Button values are reported as raw nonzero bit masks, which is accepted by input core but not normalized to boolean in the local code.

## Test/build signals
Build with gameport/input support. Runtime checks should verify initial pad detection, absence of extension-bit warnings for supported pads, stable read mask matching `cobra->exists`, and correct ABS_X/ABS_Y values in evtest.
