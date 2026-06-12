# Research: sources/linux/drivers/platform/x86/hp/tc1100-wmi.c

## Purpose

`tc1100-wmi.c` supports HP Compaq TC1100 tablet WMI extras. It exposes wireless and jogdial enable state as writable sysfs booleans and preserves those states across suspend/resume.

## Important APIs/Data Structures

- WMI GUID `C364AC71-36DB-495A-8494-B439D472A505` identifies the TC1100 interface.
- Instances `TC1100_INSTANCE_WIRELESS` and `TC1100_INSTANCE_JOGDIAL` select WMI blocks.
- `get_state()` maps firmware integer values to boolean sysfs values.
- `set_state()` maps boolean values to firmware values and writes with `wmi_set_block()`.
- `struct tc1100_data suspend_data` stores PM state when `CONFIG_PM` is enabled.

## Control Flow

Module init checks for the WMI GUID, allocates and adds a platform device, then probes a platform driver that creates the sysfs group. Sysfs show/store handlers call `get_state()` and `set_state()` for each instance. Suspend reads both booleans into `suspend_data`; resume writes them back. Exit unregisters the platform device and driver.

## Dependencies

The file depends on ACPI WMI, platform devices, sysfs, and optional PM callbacks. Kconfig limits it to non-`X86_64` builds.

## Integration Points

Userspace interacts through `/sys/devices/platform/tc1100-wmi/wireless` and `jogdial`. Firmware interaction uses WMI query/set-block calls on the TC1100 GUID.

## Risks

The sysfs macro uses `simple_strtoul()` and treats any nonzero input as enabled. Show paths return text `"Read error\n"` rather than a negative error, which differs from modern sysfs conventions. ACPI status values are stored in variables typed as `acpi_status` even though helpers return Linux-style negative errors.

## Test/Build Signals

Runtime validation requires a system exposing the TC1100 GUID. Signals include successful sysfs group creation, correct boolean mapping for wireless and jogdial, state preservation across suspend/resume, and clean error unwinding when device or driver registration fails.
