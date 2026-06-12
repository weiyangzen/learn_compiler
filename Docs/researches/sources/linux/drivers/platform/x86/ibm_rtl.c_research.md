# Research: sources/linux/drivers/platform/x86/ibm_rtl.c

## Purpose

`ibm_rtl.c` implements IBM Premium Real Time Mode support. It locates an `_RTL_` table in the BIOS Extended BIOS Data Area and exposes sysfs controls to enter or exit PRTM by writing a platform-specific command port or MMIO address.

## Important APIs/Data Structures

- Module parameters `force` and `debug` control DMI bypass and diagnostic logging.
- `struct ibm_rtl_table` maps the packed firmware table fields, including status, command, command address type, granularity, address, and command value.
- `rtl_table`, `ebda_map`, `rtl_cmd_addr`, `rtl_cmd_type`, and `rtl_cmd_width` hold mapped firmware state.
- `ibm_rtl_write()` performs synchronized mode switches.
- Sysfs attributes are `version` and writable `state` under the custom `ibm_rtl` bus root.

## Control Flow

Init rejects EFI boot and non-IBM systems unless `force` is set, finds the EBDA address, maps the EBDA size, scans for the `_RTL_` signature, reads command metadata, maps the command port/MMIO region, and creates sysfs. Writing `state` calls `ibm_rtl_write()`, which updates the table command, writes the platform command value at the mapped address, polls until firmware clears the command byte, and checks command status. Exit writes state `0` to leave PRTM, removes sysfs, and unmaps memory/ports.

## Dependencies

The file depends on DMI, EFI detection, EBDA discovery, ioremap/ioport mapping, non-atomic 64-bit IO reads for signature scanning, mutexes, and sysfs bus registration.

## Integration Points

Userspace controls the feature through `/sys/bus/ibm_rtl/devices/ibm_rtl/state` and reads `version`. Firmware integration is direct through EBDA-resident data and a platform-defined command address.

## Risks

Scanning and mapping EBDA is firmware-sensitive and disabled on EFI boot. `force` can load on unsupported systems and cause unsafe I/O. Command width handling only supports the table's 8/16/32-bit values and does not explicitly reject other widths before use. Exit intentionally changes hardware state to non-PRTM.

## Test/Build Signals

Runtime validation requires matching IBM BIOS firmware or controlled `force` testing. Signals include finding `_RTL_`, successful sysfs setup, `state` writes completing within the poll timeout, command status remaining clear, and unload returning the platform to normal mode.
