# Research: sources/linux/include/uapi/linux/f2fs.h

## Purpose
This header exposes F2FS-specific ioctl commands for atomic and volatile writes, garbage collection, defragmentation, range moves, flushes, resize, compression control, secure trim, pinning, and shutdown.

## Important APIs/Data Structures
`F2FS_IOCTL_MAGIC` names the ioctl group. Commands include `F2FS_IOC_START_ATOMIC_WRITE`, `F2FS_IOC_COMMIT_ATOMIC_WRITE`, `F2FS_IOC_GARBAGE_COLLECT`, `F2FS_IOC_DEFRAGMENT`, `F2FS_IOC_MOVE_RANGE`, `F2FS_IOC_FLUSH_DEVICE`, compression block and option ioctls, `F2FS_IOC_SEC_TRIM_FILE`, and `F2FS_IOC_IO_PRIO`. Structures include `f2fs_gc_range`, `f2fs_defragment`, `f2fs_move_range`, `f2fs_flush_device`, `f2fs_sectrim_range`, and `f2fs_comp_option`.

## Control Flow
The ABI is ioctl-centric. Userspace selects a command, supplies a typed structure or scalar, and the kernel performs filesystem maintenance or mode transitions such as starting atomic write, committing it, aborting it, or manipulating compressed data.

## Dependencies
It includes `linux/types.h` and `linux/ioctl.h`.

## Integration Points
It integrates with Android/storage tooling, filesystem tests, F2FS utilities, garbage-collection controllers, compression-aware tools, and shutdown/fault-injection code.

## Risks
Operations can alter storage layout or data durability. Incorrect range units, unaligned offsets, or wrong compression options can return errors or produce unexpected layout changes. Shutdown flags intentionally share command number with other filesystem shutdown APIs.

## Test/Build Signals
Compile-time signal is UAPI inclusion. Runtime tests need mounted F2FS filesystems exercising atomic write state, GC ranges, compression option round trips, secure trim flags, resize, and invalid argument paths.
