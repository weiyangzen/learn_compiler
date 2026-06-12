# Research: sources/linux/tools/hv/hv_vss_daemon.c

## Purpose

`hv_vss_daemon.c` implements the Hyper-V Volume Shadow Copy Service userspace daemon that freezes and thaws guest filesystems for host-initiated snapshots.

## Important APIs and Data Structures

- `vss_do_freeze()` opens a mount point and issues `FIFREEZE` or `FITHAW` ioctls.
- `is_dev_loop()` detects loop-backed block devices through `/sys/dev/block/.../loop` and recursive slave inspection.
- `vss_operate()` walks `/proc/mounts`, filters unsupported mounts, freezes/thaws eligible filesystems, and tracks `fs_frozen`.
- The main loop exchanges `struct hv_vss_msg` with `/dev/vmbus/hv_vss`.

## Control Flow

Startup parses options, optionally daemonizes, logs startup, opens and registers with `/dev/vmbus/hv_vss`, handles an initial version handshake, then polls for VSS operations. Freeze/thaw requests call `vss_operate()`, set an Hyper-V status code, and write the response. On read/write errors it reopens the device; if filesystems are still frozen before reopening, it thaws them first.

## Dependencies

The daemon depends on Linux Hyper-V and filesystem ioctl UAPIs, `/dev/vmbus/hv_vss`, `/proc/mounts`, `/sys/dev/block`, syslog, mount table helpers, and sufficient privileges to freeze filesystems.

## Integration Points

It is built by `tools/hv/Makefile` and provides the userspace side of Hyper-V backup/checkpoint integration.

## Risks

Filesystem freeze is high impact; errors must thaw already frozen filesystems, and the code explicitly avoids syslog during the actual freeze helper to reduce disk writes. Mount filtering skips read-only, vfat, and loop-backed devices, but unusual stacks can still behave unexpectedly. The root filesystem is intentionally frozen last.

## Test and Build Signals

Build success verifies Hyper-V and filesystem ioctl headers. Runtime signals include syslog registration/version messages, successful `FREEZE` and `THAW` log entries, and no lingering `fs_frozen` state after errors or daemon restarts.
