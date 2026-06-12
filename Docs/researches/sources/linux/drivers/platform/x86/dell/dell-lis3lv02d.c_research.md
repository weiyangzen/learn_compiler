# Research: sources/linux/drivers/platform/x86/dell/dell-lis3lv02d.c

## Purpose
`dell-lis3lv02d.c` instantiates an I2C `lis3lv02d` accelerometer client for Dell ACPI SMO88xx devices that expose a platform ACPI node but no usable I2C resource. It is a companion helper for Dell freefall/accelerometer hardware.

## Important APIs/Data Structures
The DMI table maps Dell product names to known accelerometer I2C addresses, usually `0x29` and sometimes `0x1d`. Globals track `i2c_addr`, the instantiated `i2c_client`, and notifier state. `probe_i2c_addr` allows risky address probing. `detect_lis3lv02d()` reads `WHO_AM_I` over SMBus and accepts known LIS3 values.

## Control Flow
On module init, the driver first checks for a matching SMO88xx platform device using `smo8800_ids`; if none exists, it exits successfully without doing anything. If no DMI address is known and probing is not enabled, it warns and exits. Otherwise it registers an I2C bus notifier and queues work. The worker finds the main I801 SMBus adapter, creates a client at the known address, or scans candidate addresses. The notifier queues work when the I801 adapter appears and clears `i2c_dev` if the client is removed.

## Dependencies
The file depends on DMI, I2C/SMBus, platform bus lookup, workqueues, bus notifiers, ACPI matching through `dell-smo8800-ids.h`, and the downstream `lis3lv02d` I2C driver.

## Integration Points
It shares SMO88xx ACPI IDs with `dell-smo8800.c`. It does not itself expose userspace ABI; it creates an I2C device so the proper accelerometer driver can bind.

## Risks
The `probe_i2c_addr` path is explicitly marked dangerous because probing arbitrary SMBus addresses can disturb hardware. Matching only the main I801 adapter relies on adapter naming. DMI coverage gaps leave accelerometers uninstantiated unless users opt into probing.

## Test/Build Signals
Build requires I2C and ACPI/platform bus support. Runtime validation should check that systems with SMO88xx platform devices and known DMI IDs instantiate one `lis3lv02d` client on the main I801 adapter, that late adapter appearance works, and that module exit unregisters the notifier and client cleanly.
