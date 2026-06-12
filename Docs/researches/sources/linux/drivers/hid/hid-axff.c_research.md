# Research: sources/linux/drivers/hid/hid-axff.c

## Purpose

`hid-axff.c` adds rumble force-feedback support for ACRUX game controllers while keeping the device usable as a normal HID gamepad. It avoids the generic HID force-feedback path and programs the controller's output report directly.

## Important APIs/Data Structures

- `struct axff_device` stores the selected output `hid_report`.
- `axff_play()` is the memless force-feedback callback. It converts strong and weak rumble magnitudes from 16-bit input API values to 8-bit device values, alternates left and right values across report fields, and sends `HID_REQ_SET_REPORT`.
- `axff_init()` locates the first input device and first output report, validates enough output fields, initializes report values to zero, registers `FF_RUMBLE`, creates a memless FF device, stores the output report, and sends an initial report.
- `ax_probe()` performs HID parse/start/open sequencing.

## Control Flow

Probe parses the report descriptor, starts HID hardware with `HID_CONNECT_DEFAULT & ~HID_CONNECT_FF`, then calls `axff_init()` when `CONFIG_HID_ACRUX_FF` is enabled. Force-feedback setup failures are warned but do not fail probe, preserving basic controller operation. Probe then opens the device immediately because the comment notes that polling must start right away to keep the controller responsive. Remove closes and stops HID hardware.

## Dependencies

The file depends on HID core, input force-feedback (`input_ff_create_memless`, `FF_RUMBLE`), slab allocation, and `hid-ids.h`. The force-feedback implementation is compiled only under `CONFIG_HID_ACRUX_FF`; otherwise `axff_init()` is a no-op.

## Integration Points

It binds USB ACRUX product IDs `0x0802` and `0xf705`. It integrates with hid-input for standard gamepad events, with input FF for rumble effects, and with HID output reports for device control. It intentionally disables HID core's default FF connection bit so its custom memless implementation owns rumble behavior.

## Risks

The driver assumes the first HID input and first output report are the correct gamepad and rumble report. Output field layout is inferred by field count, with a special exception for product `0xf705`; unexpected descriptors may produce no FF support. Rumble values are written to all report fields in alternating order, which depends on device report semantics. Immediate `hid_hw_open()` keeps polling active but also keeps the device open for the module lifetime.

## Test/Build Signals

The file builds as `module_hid_driver(ax_driver)` and exports a HID device table. Build testing should cover both `CONFIG_HID_ACRUX_FF=y/m` and disabled configurations. Runtime validation should confirm probe succeeds even if FF setup fails, `/dev/input/event*` exposes `FF_RUMBLE` when enabled, rumble effects send output reports, and remove balances `hid_hw_open()` with `hid_hw_close()`.
