# Research: sources/linux/drivers/rapidio/rio-sysfs.c

## Purpose
`rio-sysfs.c` defines RapidIO bus, device, and mport sysfs attributes. It exposes device identity, topology, route-table snapshots, raw maintenance config-space access, mport identity, and a bus-level scan trigger.

## Important APIs/Data Structures
- `rio_dev_groups[]`, `rio_bus_groups[]`, and `rio_mport_groups[]` are exported internally through `rio.h` for use by the RapidIO bus/class setup.
- Device attributes include `did`, `vid`, `device_rev`, `asm_did`, `asm_vid`, `asm_rev`, `destid`, `hopcount`, `lprev`, `lnext`, `routes`, and `modalias`.
- Binary device attribute `config` maps to `rio_read_config()` and `rio_write_config()`.
- Bus write-only attribute `scan` calls `rio_init_mports()` or `rio_mport_scan()`.
- Mport attributes include `port_destid` and `sys_size`.

## Control Flow
- Attribute show functions convert `struct device` to `struct rio_dev` or `struct rio_mport`, then print cached object fields.
- `routes_show()` walks `rdev->rswitch->route_table` and prints only valid route entries.
- `lnext_show()` prints per-switch-port downstream device names or `null`.
- `rio_dev_is_attr_visible()` hides switch-only attributes for non-switch devices.
- `rio_read_config()` bounds normal users to the first 256 bytes of config space and allows `CAP_SYS_ADMIN` to read full RapidIO maintenance space; reads are aligned into 8/16/32-bit RapidIO config operations.
- `rio_write_config()` writes within `RIO_MAINT_SPACE_SZ` using alignment-aware 8/16/32-bit writes.
- `scan_store()` parses an mport id or `RIO_MPORT_ANY`, then dispatches to scan helpers.

## Dependencies
- RapidIO object definitions and config accessors from `<linux/rio.h>` and `<linux/rio_drv.h>`.
- Internal scan helpers declared in `rio.h`.
- Linux capability checks, sysfs attribute groups, binary attributes, and device/class/bus infrastructure.

## Integration Points
- Used by the RapidIO bus and mport class to publish common sysfs files.
- The `scan` bus attribute is a user-triggered integration point into enumeration/discovery.
- Raw `config` access feeds diagnostics and low-level maintenance tools.
- The `modalias` attribute supports module autoloading for RapidIO drivers.

## Risks
- Raw config writes are powerful and can alter live fabric state; only write permission is restricted by mode, not by per-register policy.
- `routes_show()` and `lnext_show()` assume switch state is valid when attributes are visible.
- Long route tables can approach sysfs page-size limits because output is formatted into the provided buffer.
- Non-admin reads avoid undefined config space because some chips lock up, but admin reads can still trigger hardware issues.

## Test/Build Signals
- Build coverage comes from RapidIO core references to `rio_dev_groups`, `rio_bus_groups`, and `rio_mport_groups`.
- Runtime validation is visible under RapidIO device sysfs directories and by writing valid mport ids to the bus `scan` attribute.
- Config read/write behavior should be tested on aligned and unaligned offsets and with/without `CAP_SYS_ADMIN`.
