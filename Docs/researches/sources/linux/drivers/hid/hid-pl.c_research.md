# Research: sources/linux/drivers/hid/hid-pl.c

## Purpose

This driver adds force-feedback support for PantherLord, GreenAsia, Gameron, and related game controllers or adapters. It handles devices with differing output-report layouts and can split dual adapters into multiple input devices.

## Important APIs and Data Structures

When `CONFIG_PANTHERLORD_FF` is enabled, `struct plff_device` stores the output `hid_report`, maximum device value, and pointers to the strong and weak rumble fields. `hid_plff_play()` is the memless force-feedback callback. `plff_init()` discovers compatible output reports for each HID input device.

`pl_probe()` handles descriptor parsing, HID hardware start, optional `HID_QUIRK_MULTI_INPUT`, and force-feedback initialization. The device table binds Gameron adapters, GreenAsia device `0x0003`, and a Jess2/Saitek rumble pad.

## Control Flow

Probe sets `HID_QUIRK_MULTI_INPUT` when driver data requests it, parses the HID descriptor, starts HID with force-feedback connection suppressed, then calls `plff_init()`. Force-feedback initialization walks HID input devices and corresponding output reports. It recognizes a single-field four-value layout and a four-field layout, installs a memless FF handler on each input device, zeros initial rumble values, and sends an initial output report.

When user space plays a rumble effect, `hid_plff_play()` scales 16-bit Linux rumble magnitudes to the device's `maxval`, writes the strong and weak fields, and submits the output report.

## Dependencies

The driver depends on HID core, input force-feedback, slab allocation, module infrastructure, and `hid-ids.h`. Force-feedback code is compiled out to a no-op when `CONFIG_PANTHERLORD_FF` is disabled.

## Integration Points

The driver binds known USB ids and exposes standard input devices plus `FF_RUMBLE` capability. It uses generic HID for normal buttons/axes while taking ownership of rumble output reports. Multi-input quirk support integrates dual-port adapters into separate logical input devices.

## Risks

Output-report discovery relies on report order matching input device order. Unsupported layouts fail probe after HID start and stop the device. Pointers in `struct plff_device` reference HID report field storage, so report lifetime must outlive the input FF device. Third-party devices sharing ids may have incompatible descriptors.

## Test and Build Signals

Build should cover both `CONFIG_PANTHERLORD_FF=y` and disabled configurations. Runtime validation includes successful probe on supported descriptors, `FF_RUMBLE` visible in evdev, initial zero-output report, and scaled strong/weak rumble values reaching hardware without breaking generic controls.
