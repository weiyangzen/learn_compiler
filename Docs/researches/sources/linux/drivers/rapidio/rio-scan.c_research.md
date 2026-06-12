# Research: sources/linux/drivers/rapidio/rio-scan.c

## Purpose
`rio-scan.c` provides the default RapidIO fabric enumeration and discovery implementation. It assigns destination IDs and component tags when this host is the enumerator, discovers already-enumerated fabrics when this host is not the enumerator, builds switch route tables, initializes switch error-management hooks, and registers these scan operations with the RapidIO core.

## Important APIs/Data Structures
- `struct rio_id_table` tracks per-network destination ID allocation with a bitmap and spinlock.
- `rio_scan_ops` exposes `.enumerate = rio_enum_mport` and `.discover = rio_disc_mport`.
- DestID helpers: `rio_destid_alloc()`, `rio_destid_reserve()`, `rio_destid_free()`, `rio_destid_first()`, and `rio_destid_next()`.
- Fabric-walk helpers: `rio_setup_device()`, `rio_enum_peer()`, `rio_disc_peer()`, `rio_update_route_tables()`, and `rio_build_route_tables()`.
- Module parameter `scan` optionally starts enumeration/discovery from `rio_basic_attach()`.

## Control Flow
- `rio_basic_attach()` registers the default scan backend for `RIO_MPORT_ANY`; if `scan` is true it immediately calls `rio_init_mports()`.
- Enumeration starts in `rio_enum_mport()`: it refuses repeat scans, locks the local host device ID, checks link activity, allocates a `rio_net`, reserves the host destID, enables the local port, assigns a component tag, and recursively walks peers with `rio_enum_peer()`.
- `rio_enum_peer()` uses host-device locks to avoid competing enumerators, creates `rio_dev` objects with `rio_setup_device()`, initializes switch route entries back toward the host, walks active switch ports, assigns route entries for newly discovered destIDs, locks out inactive error-management-capable ports, and initializes switch EM hooks.
- Discovery starts in `rio_disc_mport()`: it waits for the discovered bit unless `RIO_SCAN_ENUM_NO_WAIT` is set, allocates a `rio_net`, reads the host destID assigned by the remote enumerator, walks route-table-derived paths with `rio_disc_peer()`, and snapshots switch route tables with `rio_build_route_tables()`.
- Device setup reads CAR/CSR identity, assembly IDs, operation capabilities, extended feature pointers, physical-layer mapping, EM feature offset, switch port information, and configures route-table storage and sysfs-visible device names.

## Dependencies
- RapidIO core internals from `rio.h`, especially route, lock, feature, device, and net helpers implemented in `rio.c`.
- RapidIO config-space accessors and register definitions from `<linux/rio*.h>`.
- Switch driver `struct rio_switch_ops` implementations for device-specific route-table and error-management behavior.
- Kernel lists, bitmaps, spinlocks, delays, device model registration, and module init infrastructure.

## Integration Points
- Registered into the core with `rio_register_scan()`, then invoked by `rio_init_mports()` or `rio_mport_scan()`.
- Creates `struct rio_net` and `struct rio_dev` instances consumed by the RapidIO bus, sysfs, switch drivers, and `rio_cm`.
- Calls switch route operations through `rio_route_add_entry()`, `rio_route_get_entry()`, and `rio_route_clr_table()`.
- Calls switch EM initialization through `rswitch->ops->em_init` after enumeration discovers a switch.

## Risks
- Enumeration races are resolved by host-device lock priority; a higher-priority remote host can force this host to abandon enumeration.
- `next_destid` and `next_comptag` are global counters, so overflow or repeated unsupported scans can break identity assignment.
- Route updates depend on `route_table` mirrors staying consistent with hardware writes.
- Discovery trusts existing route entries and can miss devices when a switch table is incomplete or stale.
- Some inactive ports are locked out only when EM is present, leaving hardware-specific behavior on older devices.

## Test/Build Signals
- Built as the "Basic RapidIO enumeration/discovery" module component and registered with `late_initcall`.
- Runtime signals are kernel logs for enumerate/discover starts, inactive links, discovery timeout, failed allocation, lost enumeration, and debug fabric-walk messages.
- Functional validation requires RapidIO hardware or emulation with active mports, switches, route tables, and host-lock behavior.
