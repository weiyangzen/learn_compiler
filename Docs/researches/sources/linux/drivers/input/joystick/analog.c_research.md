# Research: sources/linux/drivers/input/joystick/analog.c

## Purpose
This legacy gameport driver supports analog joysticks and gamepads, including CH Flightstick/Saitek-style extensions, hat switches, and split two-device configurations. It measures axis discharge timing or uses cooked gameport reads, then maps configured capabilities to input axes/buttons.

## Important APIs/data structures
`struct analog_port` stores the gameport, two possible `struct analog` devices, timing calibration, current axes/buttons, initial center values, feature masks, and read statistics. Module parameter `map` fills `analog_options[]` using named profiles such as `auto`, `gamepad`, `fcs`, and `chf`. Static masks like `ANALOG_HAT_FCS` and `ANALOG_SAITEK` describe hardware capabilities.

## Control flow
`analog_init()` parses module options and registers a `gameport_driver`. `analog_connect()` allocates a port, probes raw mode first and cooked mode second in `analog_init_port()`, calculates masks in `analog_init_masks()`, assigns a 10 ms poll handler, and registers one or two input devices. Polling alternates full axis/button reads with cheaper button-only reads where possible, then `analog_decode()` reports keys, axes, and hats.

## Dependencies
The driver depends on the gameport subsystem, precise `ktime_get()` loops, delay helpers, input core, bit operations, and `seq_buf` for generated device names. Cooked mode depends on gameport provider support for `gameport_cooked_read()` and calibration.

## Integration points
It registers as gameport driver `analog` and creates `BUS_GAMEPORT` input devices. Configuration is module-parameter driven rather than firmware driven. Input open/close starts and stops polling; disconnect reports read failure statistics.

## Risks
The code has explicit FIXME comments for per-port options; `analog_options[0]` is used during mask initialization even for other ports. Raw timing loops are sensitive to CPU speed and IRQ latency. Auto-detected masks can misclassify devices if analog lines or Saitek timing are noisy.

## Test/build signals
Build with gameport/input support. Runtime validation should check option parsing, raw and cooked probe paths, sensible ABS ranges after calibration, polling failure percentages on disconnect, and correct behavior for both single-stick and dual-gamepad profiles.
