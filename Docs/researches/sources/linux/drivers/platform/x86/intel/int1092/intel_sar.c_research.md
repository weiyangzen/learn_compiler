# Research: sources/linux/drivers/platform/x86/intel/int1092/intel_sar.c

## Purpose
This platform driver retrieves Intel modem SAR configuration from BIOS through ACPI DSM calls and exposes current SAR data and regulatory mode through sysfs.

## Important APIs/Data Structures
`wwan_sar_context` stores the DSM GUID, ACPI handle, selected regulatory value, current SAR data, and cached configuration tables. Sysfs attributes are `intc_data` and `intc_reg`. DSM command `COMMAND_ID_DEV_MODE` returns current mode; `COMMAND_ID_CONFIG_TABLE` returns per-regulatory configuration packages.

## Control Flow
Probe allocates context, parses the DSM UUID, loads configuration tables for each regulatory mode, retrieves the current device mode, creates the sysfs group, and installs an ACPI notify handler. Notifications with event `0x80` refresh device mode and notify sysfs readers. `intc_reg_store()` updates regulatory mode, recalculates SAR indexes, and notifies `intc_data`.

## Dependencies
The file depends on ACPI DSM evaluation, ACPI notifications, platform driver binding to `INTC1092`, sysfs, kobject notification, and dynamic allocation.

## Integration Points
Userspace reads `intc_data` as four integers: device mode, band table index, antenna table index, and SAR table index. Userspace may write `intc_reg` to select FCC, CE, or ISED regulatory tables, then communicate the resulting values to the modem.

## Risks
Parsing is tolerant of bad per-mode packages by leaving zeroed entries, but table-level validation failures can leave missing configuration. `update_sar_data()` only updates indexes if current mode is less than total mode count, which assumes device mode values are dense enough for that check. Probe uses non-devm allocation and must clean all table allocations on remove.

## Test/Build Signals
Build requires `CONFIG_INTEL_SAR_INT1092`. Runtime signals include successful DSM UUID parsing, nonempty sysfs files, ACPI `0x80` events causing `intc_data` notification, and correct rejection of regulatory values >= 3.
