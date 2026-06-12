# Research: sources/linux/fs/xfs/xfs_healthmon.c

## Purpose
`xfs_healthmon.c` implements the live XFS health-monitor file descriptor used by privileged userspace to receive filesystem health events. It bridges internal XFS health, shutdown, media-error, and file-range I/O error notifications into the `XFS_IOC_HEALTH_MONITOR` userspace event format, with queueing, coalescing, polling, read buffering, fd lifetime management, and mount detach handling.

## Important APIs/Data Structures
- `struct xfs_healthmon` is the monitor instance: weak `mount_cookie`, event list, preallocated unmount event, waitqueue, output buffer cursors, verbose flag, counters, mutex, and refcount.
- `struct xfs_healthmon_event` is the internal queued event with type/domain plus union payloads for lost events, metadata masks, shutdown flags, media ranges, and file I/O ranges.
- Public report functions include `xfs_healthmon_report_fs`, `xfs_healthmon_report_group`, `xfs_healthmon_report_inode`, `xfs_healthmon_report_shutdown`, `xfs_healthmon_report_media`, `xfs_healthmon_report_file_ioerror`, and `xfs_healthmon_unmount`.
- `xfs_ioc_health_monitor` creates the anonymous read-only fd; `xfs_healthmon_fops` wires `read_iter`, `poll`, `release`, `show_fdinfo`, and ioctl reconfiguration.

## Control Flow
- Creation validates privilege/root-inode/init-user-namespace, validates `struct xfs_health_monitor`, allocates a monitor, queues a `RUNNING` event, preallocates an `UNMOUNT` event, attaches to `mp->m_healthmon`, and installs an anon inode fd.
- Event producers take a ref with `xfs_healthmon_get`, build a stack event, filter health masks via `metadata_event_mask`, and call `xfs_healthmon_push`.
- `xfs_healthmon_push` rejects detached monitors, serializes the queue under `hm->lock`, emits accumulated `LOST` notifications first, merges compatible adjacent/newest events, bounds the queue, and wakes readers.
- `read_iter` sleeps or returns `-EAGAIN`, allocates a bounded formatting buffer, copies pending buffer bytes, pops queue entries, formats them as v0 `xfs_health_monitor_event` records, and copies to the user iterator.
- `xfs_healthmon_unmount` inserts the preallocated unmount event at the front, detaches the mount pointer, wakes sleepers, and drops refs.

## Dependencies
- Core XFS structures and health masks: `xfs_mount`, `xfs_inode`, `xfs_group`, `xfs_health.h`, ioctl UAPI from `xfs_fs.h`.
- Kernel fd and I/O infrastructure: anon inodes, waitqueues, `poll`, `copy_to_iter`, `copy_from_user`, inode locking.
- RCU/refcount/spinlock coordination protects weak mount attachment while allowing event producers to avoid pinning the mount.

## Integration Points
- `xfs_mount::m_healthmon` is the single live monitor attachment point.
- XFS health state transitions and error reporters call the exported report helpers.
- Userspace consumes records through the anonymous fd returned by `XFS_IOC_HEALTH_MONITOR`, and can reconfigure verbosity or test fd/mount identity through monitor ioctls.
- Tracepoints record create, insert, push, merge, lost, pop, formatting, read, release, and detach behavior.

## Risks
- The monitor intentionally keeps only a weak mount reference; all code must treat `mount_cookie` as an identity cookie, not a dereferenceable pointer except during protected detach.
- Queue overflow and allocation failure lose events; the lost counter and synthetic `LOST` event are the only recovery signal.
- Event merging is type/domain specific; incorrect merge logic can hide distinct corruptions or over-aggregate ranges.
- `read_iter` uses inode locking for output-buffer cursors and `hm->lock` for queue state, so lock ordering must remain simple to avoid deadlocks with unmount/release.
- The unmount event is preallocated because failure to notify userspace at teardown would strand monitoring daemons.

## Test/Build Signals
- Build coverage requires `xfs_healthmon.h`, XFS health mask conversion helpers, UAPI `xfs_health_monitor*` definitions, and `m_healthmon` in `struct xfs_mount`.
- Runtime signals include `poll` readiness, EOF-like reads after detach, fdinfo `state/dev/format/events/lost`, and tracepoints.
- Error-path tests should cover duplicate monitor attach (`-EEXIST`), invalid flags/format/padding, non-root-inode or non-admin callers, nonblocking empty reads, unmount races, and forced queue overflow/lost-event handling.
