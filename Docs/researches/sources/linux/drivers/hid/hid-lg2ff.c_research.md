# Research: sources/linux/drivers/hid/hid-lg2ff.c

## Purpose

`hid-lg2ff.c` implements variant-2 rumble force feedback for Logitech RumblePad-style devices. It registers a memless input force-feedback handler that converts Linux `FF_RUMBLE` magnitudes into the device's 7-byte output report format.

## Important APIs and Data Structures

- `struct lg2ff_device` stores the validated output `hid_report` used for all rumble commands.
- `play_effect()` is the memless FF callback. It scales 16-bit weak/strong rumble magnitudes to 8-bit fields and writes either an enable command (`0x51`) or stop command (`0xf3`).
- `lg2ff_init()` locates the first HID input device, validates output report 0 has at least seven values, allocates state, sets `FF_RUMBLE`, creates a memless FF device, initializes a stop report, and sends it.

## Control Flow

`hid-lg.c` calls `lg2ff_init()` when the selected device table entry carries the `LG_FF2` quirk. Initialization attaches `lg2ff_device` as private memless data. Later, input FF playback calls `play_effect()`, which updates selected report values and submits the report with `hid_hw_request()`.

## Dependencies

The file depends on the input FF core, HID report validation/request APIs, slab allocation, and the shared `hid-lg.h` declaration. It expects `hid-lg.c` to have already parsed and started HID with custom FF connection handling.

## Integration Points

The initializer is conditionally compiled into `hid-logitech` when `CONFIG_LOGIRUMBLEPAD2_FF` is enabled. Its only external entry point is `lg2ff_init()`, declared in `hid-lg.h` and called from the main Logitech probe path.

## Risks

The code assumes the first HID input is the correct force-feedback input device and that output report 0 field 0 uses the expected seven-value layout. There is no explicit locking around shared report values, relying on the input FF/memless call context and simple device usage. Scaling truncates magnitudes to 8 bits, which is expected but loses resolution.

## Test and Build Signals

Build coverage is selected by `CONFIG_LOGIRUMBLEPAD2_FF`. Runtime signals include successful `lg2ff_init()` without `no inputs found` or validation failure, `FF_RUMBLE` visible on the input device, an initial stop report sent on probe, and rumble playback producing weak/strong motor output with stop reports when magnitudes return to zero.
