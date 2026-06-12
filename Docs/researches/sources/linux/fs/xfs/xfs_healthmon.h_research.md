# Research: sources/linux/fs/xfs/xfs_healthmon.h

## Purpose
`xfs_healthmon.h` declares the internal data model and public entry points for XFS live health monitoring. It is the contract between the monitor implementation, XFS health/error producers, and ioctl setup code.

## Important APIs/Data Structures
- `struct xfs_healthmon` owns monitor lifetime, weak mount identity, event queue state, waitqueue, read formatting buffer, counters, and verbosity.
- `enum xfs_healthmon_type` classifies events: running, lost, unmount, shutdown, metadata health, media error, buffered/direct I/O failures, and data loss.
- `enum xfs_healthmon_domain` scopes events to the mount, filesystem metadata, AG, inode, realtime group, devices, or file range.
- `struct xfs_healthmon_event` carries the event union payload: masks, group number, inode number/generation, shutdown flags, disk address ranges, or file byte ranges.
- Prototypes expose monitor lifecycle and reporting: `xfs_healthmon_unmount`, metadata report helpers, shutdown/media/file I/O error helpers, and `xfs_ioc_health_monitor`.

## Control Flow
- Producers construct events using the declared type/domain values and call the matching report helper.
- The ioctl path creates `struct xfs_healthmon` instances and returns the monitor fd.
- Unmount calls `xfs_healthmon_unmount` to emit teardown state and detach the weak mount association.

## Dependencies
- Depends on XFS core types: `struct xfs_mount`, `struct xfs_group`, `struct xfs_inode`, `xfs_ino_t`, `xfs_daddr_t`, `enum xfs_device`.
- Depends on kernel userspace I/O types via `struct file`, `__user`, `loff_t`, and `struct fserror_event`.
- Event payload masks rely on XFS sickness flag namespaces from the health subsystem.

## Integration Points
- `struct xfs_mount` stores an RCU pointer to `struct xfs_healthmon`; this header defines the pointed-to object.
- XFS health code reports mask transitions through the metadata helpers.
- Filesystem shutdown and media failure paths call the specialized report functions.
- The VFS ioctl layer enters via `xfs_ioc_health_monitor`.

## Risks
- `mount_cookie` is explicitly a weak reference and must not be dereferenced by generic users.
- The event union requires callers to match payload fields to `type` and `domain`; mismatches produce bad userspace records.
- Adding event types or domains requires updating both this header and the formatter/mapping tables in `xfs_healthmon.c`.
- Queue and buffer counters are protected by different locks, so users must follow the implementation's locking expectations.

## Test/Build Signals
- Compile failures here usually indicate missing forward declarations, UAPI drift, or new enum values not reflected in the C formatter.
- ABI-facing tests should verify every enum maps to a userspace `XFS_HEALTH_MONITOR_*` value.
- Static checks should confirm all report helpers have definitions and all event payloads are initialized before queueing.
