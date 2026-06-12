# Research: sources/linux/drivers/hid/hid-mf.c

## Purpose

This file provides force-feedback support for Mayflash controller adapters that identify with DragonRise vendor IDs. It maps each adapter output report to a corresponding input device and exposes memless rumble.

## Important APIs and data structures

- `struct mf_device` stores the HID output report used for one input's rumble command.
- `mf_play` converts 16-bit strong and weak rumble magnitudes to 8-bit report bytes, writes them into the first output field, and sends the report.
- `mf_init` iterates output reports and HID inputs together to install one memless FF handler per input.
- `mf_devices` associates Mayflash/DragonRise products with optional `HID_QUIRK_MULTI_INPUT`.

## Control flow

Probe applies any device-table quirks to `hid->quirks`, parses the HID descriptor, starts hardware with default input handling but without generic HID force-feedback, and calls `mf_init`. Initialization walks every output report, validates that field 0 has at least two values, advances through the HID input list, allocates a per-input `mf_device`, enables `FF_RUMBLE`, creates a memless FF handler, zeros the rumble report, and sends the zeroed report to stop vibration. During playback, `mf_play` scales and writes weak/strong bytes, then issues `HID_REQ_SET_REPORT`.

## Dependencies

The driver depends on HID core, input force-feedback support, slab allocation, DragonRise/Mayflash IDs from `hid-ids.h`, and HID quirk flags.

## Integration points

It binds several DragonRise IDs used by Mayflash PS3, DolphinBar, and GameCube adapters. For multi-port adapters, `HID_QUIRK_MULTI_INPUT` causes separate input devices, and `mf_init` pairs each output report with the next input.

## Risks

The code assumes output reports and input devices appear in matching order. A descriptor with more reports than inputs or malformed output fields fails probe. Some supported IDs require `HID_QUIRK_MULTI_INPUT` while one explicitly does not; wrong quirk data would change input/report pairing. Allocation failures after earlier inputs have registered FF may leave partial functionality until device teardown.

## Test and build signals

Build signals include `module_hid_driver(mf_driver)`, `MODULE_DEVICE_TABLE`, and GPL metadata. Runtime signals include successful HID parse/start, Mayflash info log, `FF_RUMBLE` capability on each adapter input, initial zero-output reports, and rumble commands producing expected weak/strong motor behavior.
