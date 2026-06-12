# Research: sources/linux/drivers/platform/x86/msi-wmi-platform.c

## Purpose
This WMI driver supports MSI notebook platform features exposed through GUID `ABBC0F6E-8EA1-11D1-00A0-C90629100000`. It validates the WMI/EC interface, exposes fan RPMs through HWMON, and provides debugfs access to raw WMI methods.

## Important APIs/Data Structures
`struct msi_wmi_platform_data` stores the WMI device and a mutex because firmware WMI methods are not thread-safe. `struct msi_wmi_platform_debugfs_data` stores a method ID, buffer lock, and 32-byte buffer. `enum msi_wmi_platform_method` enumerates get/set package, EC, BIOS, SMBus, battery, temperature, thermal, fan, device, power, debug, AP, data, and WMI methods.

## Control Flow
Module init enforces an MSI DMI whitelist unless `force` is set, then registers the WMI driver. Probe allocates state, initializes the mutex, queries `GET_WMI` for interface version 2, queries `GET_EC` for EC flags and Tiger Lake status, creates debugfs files for all methods, and registers a HWMON device. HWMON reads call `GET_FAN` and convert firmware period values to RPM using `480000 / value`.

## Dependencies
It depends on WMI, ACPI buffer methods, DMI, debugfs, HWMON, mutexes, rwsems, bitfield helpers, and unaligned big-endian reads.

## Integration Points
HWMON exposes four fan input channels named `msi_wmi_platform`. Debugfs creates one writable/readable raw method file per platform method, using fixed 32-byte buffers. The DMI whitelist exists because the GUID is known to be reused by non-MSI firmware.

## Risks
The raw debugfs interface is powerful and mode `0600`, but still passes user-supplied buffers to firmware. The WMI parser requires exact 32-byte buffers and a nonzero first byte as success. The EC Tiger Lake and interface-version gates may reject otherwise functional firmware unless `force` is used.

## Test/Build Signals
Build signals include WMI, HWMON, and debugfs APIs. Runtime tests should verify DMI/interface/EC gates, mutex-serialized WMI queries, fan RPM conversion for zero and nonzero values, debugfs read/write behavior, and removal cleanup through devm actions.
