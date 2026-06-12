# Research: sources/linux/drivers/hid/hid-megaworld.c

## Purpose

This file adds rumble force-feedback support for Mega World gamepads. The generic HID input path is used for normal input, while this driver supplies a custom memless force-feedback output path for vibration.

## Important APIs and data structures

- `struct mwctrl_device` stores the selected HID output report and pointers to the weak and strong report fields.
- `mwctrl_play` is the memless force-feedback callback. It scales 16-bit rumble magnitudes down to 8-bit report values by shifting right by eight.
- `mwctrl_init` validates output report fields, creates the memless FF device, initializes fixed report values, and records field pointers.
- `mwctrl_driver` provides `.probe` and a Mega World USB device ID table.

## Control flow

Probe parses the HID descriptor, starts hardware with default input connection but without generic HID force feedback, and then calls `mwctrl_init`. Initialization requires at least one HID input device, validates four one-value output fields, allocates `mwctrl_device`, enables `FF_RUMBLE`, and registers `input_ff_create_memless`. When userspace plays a rumble effect, `mwctrl_play` writes the strong and weak magnitudes into report fields 2 and 3, then sends the report with `hid_hw_request(..., HID_REQ_SET_REPORT)`. If initialization fails after hardware start, probe stops HID hardware.

## Dependencies

The driver uses HID core parsing/start/request helpers, input force-feedback APIs, slab allocation, and Mega World IDs from `hid-ids.h`.

## Integration points

The driver binds `USB_VENDOR_MEGAWORLD` and `USB_DEVICE_ID_MEGAWORLD_GAMEPAD`. It integrates with evdev/input by adding `FF_RUMBLE` capability to the first HID input device and leaves normal button/axis handling to the HID input stack.

## Risks

The report layout is assumed to have four output fields with fixed meanings; unsupported firmware variants may fail validation or receive wrong values. The allocated `mwctrl_device` is tied to the input FF lifecycle rather than explicit driver cleanup. The driver only configures the first HID input device, so multi-interface or unusual devices would need additional handling.

## Test and build signals

Build signals are `module_hid_driver(mwctrl_driver)`, `MODULE_DEVICE_TABLE`, and GPL module metadata. Runtime signals include successful HID parse/start, successful validation of all four output fields, presence of `FF_RUMBLE` on the input device, and visible vibration when weak or strong rumble effects are sent.
