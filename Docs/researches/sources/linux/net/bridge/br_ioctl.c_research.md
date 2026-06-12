# Research: sources/linux/net/bridge/br_ioctl.c

## Purpose
`br_ioctl.c` implements deprecated bridge ioctl compatibility. It translates old bridge control commands into modern bridge operations for listing bridges, creating/deleting bridges, adding/removing ports, reading bridge/port state, changing STP timers and priorities, and dumping FDB entries.

## Important APIs and Data Structures
- `br_dev_siocdevprivate()` handles legacy `SIOCDEVPRIVATE` bridge commands on a bridge netdevice.
- `br_ioctl_stub()` handles deviceless and bridge-specific ioctl commands such as `SIOCBRADDBR`, `SIOCBRDELBR`, `SIOCBRADDIF`, and `SIOCBRDELIF`.
- `old_deviceless()` handles legacy commands that are not tied to an existing bridge device.
- Helper APIs include `get_bridge_ifindices()`, `get_port_ifindices()`, `get_fdb_entries()`, `add_del_if()`, and `br_dev_read_uargs()`.
- User ABI structures include `struct __bridge_info`, `struct __port_info`, and `struct __fdb_entry`.

## Control Flow
- `br_dev_read_uargs()` copies two to four unsigned long arguments from user memory, with compat syscall support for 32-bit argument arrays.
- Bridge-private commands decode `args[0]` and call bridge operations such as `br_add_if()`, `br_del_if()`, `br_set_forward_delay()`, `br_stp_set_enabled()`, `br_stp_set_bridge_priority()`, or `br_fdb_fillbuf()`.
- State read commands snapshot bridge or port fields under RCU and copy fixed ABI structures back to userspace.
- Deviceless commands list bridge ifindices or create/delete bridge devices by copied interface name.
- `br_ioctl_stub()` takes `rtnl_lock()` around mutating or lookup-heavy ioctl handling and checks capabilities before administrative changes.

## Dependencies
- Depends on bridge lifecycle APIs from `br_if.c`, STP timer/priority setters, FDB legacy dump from `br_fdb.c`, net namespace capability checks, RTNL locking, RCU netdevice iteration, and uaccess helpers.
- Uses legacy constants from bridge ioctl/uapi headers.

## Integration Points
- Provides compatibility for older tools using `brctl`-style ioctl paths instead of rtnetlink.
- Mutating calls ultimately route to the same bridge add/delete and port add/delete helpers used by newer control planes.
- FDB dump compatibility depends on `br_fdb_fillbuf()` preserving the old `struct __fdb_entry` layout.

## Risks
- This is a legacy ABI with 32/64-bit compat handling; argument sizing and pointer conversion are easy to break.
- Fixed-size copies and page-limited FDB buffers constrain output; callers must handle partial FDB reads via offsets.
- Some state is read under RCU while other operations require RTNL; lock expectations vary per command.
- User-provided interface names and ifindices require strict bounds and capability checks to avoid unsafe operations.

## Test and Build Signals
- Exercise legacy bridge creation/deletion, bridge listing, port listing, add/delete interface, bridge/port info reads, timer/priority writes, and FDB entry reads.
- Compat syscall builds should cover `in_compat_syscall()` argument translation.
- Permission tests should verify `CAP_NET_ADMIN` gates all administrative mutations.
