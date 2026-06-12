# Research: sources/linux/include/uapi/linux/loop.h

## Purpose
This header defines the loop block device userspace ABI for associating regular files with `/dev/loop*`, configuring loop status, and controlling `/dev/loop-control`.

## Important APIs/data structures
- Loop flags include read-only, autoclear, partition scan, and direct I/O; separate masks define what can be set or cleared through legacy status ioctls and `LOOP_CONFIGURE`.
- `struct loop_info` is the legacy status ABI using older device/inode field types.
- `struct loop_info64` is the current status/configuration ABI with 64-bit sizes, offsets, sizelimit, file/crypt names, flags, and obsolete encryption fields.
- `struct loop_config` atomically supplies backing fd, block size, and `loop_info64` for `LOOP_CONFIGURE`.
- Ioctls include `LOOP_SET_FD`, `LOOP_CLR_FD`, status get/set, `LOOP_CHANGE_FD`, capacity/direct-I/O/block-size changes, `LOOP_CONFIGURE`, and loop-control add/remove/get-free.

## Control flow
Userspace finds or creates a loop device, binds it to a backing file with `LOOP_SET_FD` or atomically with `LOOP_CONFIGURE`, optionally configures status flags and block size, uses it as a block device, then clears it or relies on autoclear. `/dev/loop-control` provides dynamic allocation and removal.

## Dependencies
The header depends on `asm/posix_types.h` for legacy device types and `linux/types.h` for fixed-width integers.

## Integration points
It integrates with block devices, mount/setup tools, container image tooling, filesystem tests, partition scanning, and direct-I/O-capable backing files.

## Risks
Legacy encryption fields are obsolete but ABI-visible. Flag mutability differs by ioctl, so callers must use the right path for read-only and direct-I/O setup. Atomic `LOOP_CONFIGURE` avoids races present in multi-ioctl setup. Struct layout must remain compatible across 32/64-bit userspace.

## Test/build signals
Signals include loop selftests, losetup-style integration tests, legacy and 64-bit status round trips, `LOOP_CONFIGURE` atomic setup tests, partition scan behavior, direct-I/O validation, autoclear behavior, and loop-control allocation tests.
