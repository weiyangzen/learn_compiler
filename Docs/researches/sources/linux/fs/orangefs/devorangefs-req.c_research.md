# Research: sources/linux/fs/orangefs/devorangefs-req.c

## Purpose
This file implements the `/dev/pvfs2-req` character device used by the OrangeFS userspace client daemon. It is the kernel/userspace transport for tagged upcalls and downcalls, buffer-map setup, remount control, debug control, daemon liveness checks, and request polling.

## Important APIs and Data Structures
Public functions include `orangefs_dev_init()`, `orangefs_dev_cleanup()`, `is_daemon_in_service()`, and `__is_daemon_in_service()`. Important file operations are `orangefs_devreq_open()`, `orangefs_devreq_read()`, `orangefs_devreq_write_iter()`, `orangefs_devreq_release()`, `orangefs_devreq_ioctl()`, optional `orangefs_devreq_compat_ioctl()`, and `orangefs_devreq_poll()`. Key state includes `orangefs_userspace_version`, `open_access_count`, `devreq_mutex`, the request list, the in-progress hash table, operation tags, and ioctl command constants from `orangefs-dev-proto.h`.

## Control Flow
Open requires init user namespace, `O_NONBLOCK`, and single-client access. Reads pull the next eligible operation from `orangefs_request_list`, skip operations blocked by pending mounts, copy protocol version, magic, tag, and upcall data to userspace, then move the operation to the in-progress hash and mark it in progress. Writes receive a downcall header, validate userspace protocol version and magic, remove the tagged operation from the in-progress hash, copy the downcall, optionally copy a READDIR trailer buffer, and complete or release the waiting operation. Release finalizes the buffer map, marks mounts pending, purges waiting and in-progress operations, runs down slots, resets daemon state, and allows a future daemon instance. Ioctls expose protocol sizing, buffer mapping, remount-all, upstream flag, and debugfs mask/string updates.

## Dependencies
The file depends on OrangeFS operation queues and locks from `orangefs-mod.c`, buffer-map management from `orangefs-bufmap.c`, debugfs control entry points, superblock remount helpers, waitqueue purge helpers, protocol structures, user-copy helpers, compat ioctl support, character-device registration, and poll APIs.

## Integration Points
Every OrangeFS VFS operation submitted through `service_operation()` eventually waits for this device path to deliver its upcall and receive its downcall. The buffer-map ioctl must be called by the daemon before high-throughput I/O can use shared memory slots. Sysfs/debugfs controls and remount recovery also route through this device.

## Risks
This is a concurrency and ABI boundary. Incorrect tag handling can wake the wrong operation or leak an in-progress op. User-copy failures must restore queued operations correctly. READDIR trailers are dynamically allocated and must only be accepted for READDIR downcalls. Daemon crash/restart paths mark operations purged and can force retries, remounts, or `-EIO`. Single-open enforcement and nonblocking I/O are required assumptions for the daemon protocol.

## Test and Build Signals
Build signals include character-device registration, compat ioctl builds, and references to request-list globals resolving. Runtime tests should cover daemon open exclusivity, ioctl sizing and map setup, poll/read/write cycles, invalid magic/version rejection, READDIR trailer validation, daemon crash cleanup, remount-all, and recovery of purged operations.
