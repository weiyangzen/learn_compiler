# Research: sources/linux/drivers/hid/i2c-hid/i2c-hid-acpi.c

## Purpose
This file implements the ACPI front end for HID-over-I2C devices. It obtains the HID descriptor register address from the ACPI HID I2C `_DSM`, applies ACPI power handling, supplies ACPI-specific callbacks to the shared I2C HID core, and registers an I2C driver for ACPI HID-over-I2C IDs.

## Important APIs/Data Structures
- `struct i2c_hid_acpi` embeds `struct i2chid_ops` and stores the ACPI companion device.
- `i2c_hid_acpi_blacklist[]` rejects ACPI devices known to use PNP0C50-style IDs without being compatible or causing wake/interrupt problems.
- `i2c_hid_guid` is the HID I2C Device GUID used for the ACPI `_DSM` call.
- `i2c_hid_acpi_get_descriptor()` evaluates `_DSM` function 1 and returns the HID descriptor address.
- `i2c_hid_acpi_restore_sequence()` and `i2c_hid_acpi_shutdown_tail()` are callbacks passed to the core.
- `i2c_hid_acpi_probe()` allocates state, reads the descriptor address, fixes ACPI power, and calls `i2c_hid_core_probe()`.

## Control Flow
The I2C core matches ACPI IDs `ACPI0C50` or `PNP0C50` and calls probe. Probe allocates ACPI front-end state, records the ACPI companion, installs shutdown and restore callbacks, rejects blacklisted ACPI IDs, evaluates the HID I2C `_DSM` to get the descriptor address, calls `acpi_device_fix_up_power()`, and delegates device setup to the shared core. During restore, the callback re-reads the descriptor through ACPI. During shutdown tail, it powers the ACPI device to `D3_COLD`.

## Dependencies
- Includes ACPI, I2C, PM, UUID, module, kernel, and device headers.
- Depends on `i2c-hid.h` for `struct i2chid_ops`, `i2c_hid_core_probe`, `i2c_hid_core_remove`, `i2c_hid_core_shutdown`, and `i2c_hid_core_pm`.
- Requires ACPI `_DSM` support and an ACPI companion on the I2C client.

## Integration Points
- Registers an `i2c_driver` named `i2c_hid_acpi` with asynchronous probe preference and ACPI match table.
- Supplies ACPI-specific descriptor lookup and power transitions while the shared I2C HID core handles HID protocol operation.
- The blacklist prevents known incompatible ACPI nodes from reaching the core.

## Risks
- `_DSM` descriptor values are returned through an `int` path and stored as `u16`; unexpected ACPI values outside the descriptor-address range would be truncated after passing the error check.
- The restore callback ignores the return value of descriptor lookup, so restore-time ACPI failures may only be visible through ACPI error logging.
- ACPI blacklist coverage is intentionally narrow; other incompatible devices with standard IDs could still bind.

## Test/Build Signals
- Build signal: the file must compile when `CONFIG_I2C_HID_ACPI` selects the core and ACPI APIs are available.
- Runtime signal: matching ACPI I2C HID devices should call into the core with a valid descriptor address; blacklisted IDs should return `-ENODEV`.
- Power signal: shutdown should transition the ACPI device to `D3_COLD`, and suspend/resume should use the core PM callbacks with the ACPI restore sequence.
