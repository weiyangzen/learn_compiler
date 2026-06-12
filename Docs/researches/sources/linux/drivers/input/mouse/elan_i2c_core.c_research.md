# Research: sources/linux/drivers/input/mouse/elan_i2c_core.c

## Purpose

This file is the transport-neutral core for Elan I2C/SMBus touchpads. It chooses an I2C or SMBus backend, initializes the device, queries product and geometry information, exposes sysfs diagnostics and firmware update controls, configures input devices, handles IRQ reports for touchpad and optional trackpoint data, and implements suspend/resume behavior.

## Important APIs and Data Structures

The main private state is `struct elan_tp_data`. It stores the I2C client, input devices, regulator, selected `struct elan_transport_ops`, firmware-update completion/state, sysfs mutex, coordinate and resolution data, product/version/checksum details, report features/length, pressure adjustment, mode bits, firmware page metadata, baseline state, clickpad/middle-button flags, and quirks.

Important functions include `elan_i2c_lookup_quirks()`, `elan_get_fwinfo()`, `elan_set_power()`, `elan_sleep()`, `elan_query_product()`, `elan_initialize()`, `elan_query_device_info()`, `elan_query_device_parameters()`, `elan_update_firmware()`, `elan_calibrate()`, `elan_acquire_baseline()`, `elan_report_contact()`, `elan_report_absolute()`, `elan_report_trackpoint()`, `elan_isr()`, `elan_setup_input_device()`, `elan_setup_trackpoint_input_device()`, `elan_probe()`, `elan_suspend()`, and `elan_resume()`.

## Control Flow

Probe chooses the I2C transport when raw I2C is supported and enabled; otherwise it chooses SMBus when required SMBus capabilities exist. It allocates state, enables the regulator, verifies an address response, initializes the touchpad, queries identity and device information, calculates firmware update geometry, queries coordinate parameters, configures input devices, requests a threaded IRQ, and registers the touchpad and optional trackpoint input devices.

Initialization resets unless skipped, reads product/pattern/sample information, handles special ASUS firmware wakeup ordering, sets absolute mode, and wakes the device. Firmware update sysfs flow requests a product-specific firmware name, validates the firmware signature, locks sysfs operations, disables IRQs during update, enters IAP through the transport, writes valid pages after the boot area, waits for reset/finish, compares software and device checksums, and reinitializes on success.

IRQ flow completes firmware-update waits when `in_fw_update` is set. Otherwise it fetches a report through the transport, dispatches normal or high-precision touchpad reports to `elan_report_absolute()`, and dispatches trackpoint reports to `elan_report_trackpoint()`. Suspend locks out sysfs, disables IRQ, then either sleeps for wake-capable devices or powers down and disables the regulator. Resume enables the regulator when needed, powers up, initializes, and re-enables IRQ.

## Dependencies

The file depends on Linux I2C, input MT, interrupt, firmware, ACPI/OF matching, properties, regulator, PM wake IRQ, completion, mutex guard helpers, and unaligned helpers. It depends on `elan_i2c.h` for all transport callbacks, report constants, firmware constants, and product IDs.

## Integration Points

The selected `elan_transport_ops` is the boundary between policy and bus protocol. Firmware loading integrates with the kernel firmware loader and device sysfs. Input integration creates an Elan touchpad device and optionally an Elan TrackPoint device. Platform firmware integration uses ACPI/OF IDs and device properties such as coordinate size, trace counts, physical millimeters, clickpad, middle button, and trackpoint.

## Risks

Firmware update is high-risk because it disables IRQs, changes IAP mode, depends on page-size metadata, and verifies only after writing many pages. Sysfs operations and suspend are serialized with `sysfs_mutex`; missing that lock around new device operations could race power changes. Geometry depends on firmware or device properties; invalid trace counts or dimensions could produce bad width/resolution values. Report parsing trusts transport-provided report lengths and shared offsets. Resume may skip reset for quick-wakeup quirks, so initialization must tolerate prior state.

## Test and Build Signals

Build signals include successful module compilation with both optional transports and ACPI/OF tables. Runtime signals include successful probe logs with module/firmware/sample/IAP versions, correct input capabilities, valid touch and high-precision reports, optional trackpoint registration when requested, sysfs product/version/checksum/mode values, firmware update checksum match, calibration completion, baseline acquire/read behavior, and suspend/resume with and without wake capability.
