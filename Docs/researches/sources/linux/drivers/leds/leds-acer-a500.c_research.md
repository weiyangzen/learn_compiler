# Research: sources/linux/drivers/leds/leds-acer-a500.c

## Purpose
This platform driver controls the Acer Iconia Tab A500 power-button LEDs through the embedded controller regmap. It exposes separate white and orange single-bit LEDs.

## Important APIs/Data Structures
`struct a500_led` embeds a `led_classdev`, an enable register sequence, a pointer to the other LED, and the EC regmap. Constant `reg_sequence` arrays define reset, white enable, and orange enable commands.

## Control Flow
Probe obtains the parent `KB930` regmap, resets both LEDs, allocates two LED objects, wires their `other` pointers, sets names and `max_brightness = 1`, and registers both with devres. Brightness setting builds a short EC command sequence: if enabling, it writes that LED's enable sequence; if disabling while the other LED is on, it switches to the other LED's enable sequence; otherwise it writes the reset sequence. The write is done with `regmap_multi_reg_write()`.

## Dependencies
The file depends on platform-device binding, parent EC regmap, LED class, and fixed EC command delays encoded in `reg_sequence`.

## Integration Points
It integrates below an Acer A500 EC parent that exposes the `KB930` regmap. User space sees `white:power` and `orange:power` LED class devices.

## Risks
The hardware appears to allow only one color state at a time, so the callback must preserve the other LED's visible state. There is no explicit mutex in this file; serialization relies on LED core/sysfs behavior and regmap internals.

## Test/Build Signals
Build coverage is platform driver compilation with regmap and LED class. Runtime signals are successful regmap discovery, both LEDs registering, correct switching between white/orange/off, and no stale state after repeated brightness writes.
