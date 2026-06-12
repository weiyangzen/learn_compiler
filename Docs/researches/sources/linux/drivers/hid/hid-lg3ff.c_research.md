# Research: sources/linux/drivers/hid/hid-lg3ff.c

## Purpose

`hid-lg3ff.c` implements force feedback for the Logitech Flight System G940. It registers memless support for constant force and autocenter commands using the G940's large output report layout.

## Important APIs and Data Structures

- `hid_lg3ff_play()` handles `FF_CONSTANT` effects by clearing the output report, placing command `0x51`, and writing X/Y force bytes at field indices 1 and 31 with inverted signs.
- `hid_lg3ff_set_autocenter()` writes the experimentally determined autocenter command values at X and Y field ranges.
- `ff3_joystick_ac` declares supported `FF_CONSTANT` and `FF_AUTOCENTER` bits.
- `lg3ff_init()` validates that output report 0 exposes at least 35 values, sets FF bits, creates the memless FF device, and installs the autocenter callback.

## Control Flow

The main Logitech driver calls `lg3ff_init()` for devices flagged with `LG_FF3`. Runtime force feedback enters through the memless callback, which fetches the first output report from the HID output report list, rewrites the report values, and sends it with `hid_hw_request()`. Autocenter requests are handled through `dev->ff->set_autocenter`.

## Dependencies

This file depends on HID core report lists, input FF memless support, and the shared `hid-lg.h` prototype. It assumes the G940 report format described in the source comments and that the main driver has already handled HID parse/start.

## Integration Points

The initializer is included in `hid-logitech` when `CONFIG_LOGIG940_FF` is enabled and is selected by the main device table for `USB_DEVICE_ID_LOGITECH_FLIGHT_SYSTEM_G940`. It exposes capabilities through the standard Linux input force-feedback interface.

## Risks

The implementation is tightly coupled to the G940's 63-field output report and uses hardcoded indices. It clears the entire report value area based on report count before each constant effect, which is appropriate for this simple use but could erase unsupported fields if the descriptor changes. Comments note the physical deadman switch must be covered for effects to work, so software tests can appear to fail without the hardware condition.

## Test and Build Signals

Build coverage is selected by `CONFIG_LOGIG940_FF`. Runtime signals include successful output report validation, `FF_CONSTANT` and `FF_AUTOCENTER` bits on the input device, accepted memless FF creation, constant force movement on both axes, and autocenter commands working when the hardware deadman switch condition is satisfied.
