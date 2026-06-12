# Research: sources/linux/include/uapi/linux/magic.h

## Purpose
This header exports magic numbers used to identify filesystem and pseudo-filesystem types, stack sentinels, and special kernel-backed filesystems.

## Important APIs/data structures
- Macros define superblock magic values for many filesystems, including ext, btrfs, xfs, f2fs, erofs, tmpfs, squashfs, fuse, cgroup, proc, sysfs, nsfs, bpf, zonefs, pidfs, guest_memfd, and many legacy filesystems.
- String magic values are retained for ReiserFS variants.
- No structs or functions are defined; the ABI is the numeric/string constants.

## Control flow
There is no runtime control flow in the header. Userspace commonly obtains a filesystem magic value from `statfs`/`statx`-adjacent interfaces and compares it to these constants.

## Dependencies
The header is standalone behind its include guard.

## Integration points
It integrates with filesystem detection tools, mount utilities, sandbox/container runtimes, backup/indexing software, and kernel selftests that validate filesystem type reporting.

## Risks
Values are ABI identifiers and must not be changed or reused. Some comments mark guessed or random historical values, so consumers should use them only for identification, not semantic capability inference. Multiple ext filesystems intentionally share `0xEF53`.

## Test/build signals
Signals include UAPI compile tests and runtime `statfs` tests that compare known mounted filesystem types with the exported constants.
