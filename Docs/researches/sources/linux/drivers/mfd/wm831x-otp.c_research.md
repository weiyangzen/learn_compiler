# Research: sources/linux/drivers/mfd/wm831x-otp.c

## Purpose
This file exposes the WM831x one-time-programmed unique identifier and feeds it into kernel randomness during device initialization. It creates a read-only sysfs attribute for userspace inspection and supplies init/exit helpers for the WM831x core.

## Important APIs/data structures
`WM831X_UNIQUE_ID_LEN` defines a 16-byte identifier. `wm831x_unique_id_read()` reads eight 16-bit unique ID registers into a byte array. `unique_id_show()` formats the value as a continuous hex string through the `DEVICE_ATTR_RO(unique_id)` sysfs attribute. Public functions are `wm831x_otp_init()` and `wm831x_otp_exit()`.

## Control flow
Core init calls `wm831x_otp_init()`. The function first tries to create the `unique_id` sysfs file on the parent device and logs but does not immediately fail if that file cannot be created. It then reads the unique ID registers; on success it calls `add_device_randomness()` with the 16 bytes, and on failure logs an error and returns that read error. `unique_id_show()` performs a fresh register read each time the attribute is read and returns an empty read if the hardware access fails. Exit removes the sysfs file.

## Dependencies
The file depends on the WM831x core and OTP register definitions, Linux device attributes, and `add_device_randomness()`. All hardware access is through `wm831x_reg_read()`, so a valid core device and regmap must already exist.

## Integration points
`wm831x_device_init()` invokes this after core child setup. Userspace sees the resulting `unique_id` attribute under the PMIC device. The entropy contribution integrates with the kernel random subsystem and is useful even when no child driver consumes OTP data directly.

## Risks
Returning zero bytes from `unique_id_show()` on read failure can make userspace see an empty file rather than an explicit error. Sysfs creation failure is logged but overwritten by the later unique-ID read result, so the caller may not notice a missing attribute. The register loop assumes the 16-byte ID is stored as consecutive 16-bit big-endian halves starting at `WM831X_UNIQUE_ID_1`.

## Test/build signals
Build coverage comes with WM831x core. Runtime signals are a present `unique_id` read-only sysfs attribute, a 32-hex-digit output line, and no `"Failed to read UUID"` or `"Unique ID attribute not created"` diagnostics. Hardware or regmap failures should be visible as logged read errors during init or empty sysfs reads.
