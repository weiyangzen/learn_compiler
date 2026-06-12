# Research: sources/linux/include/uapi/linux/btrfs.h

## Purpose
This header defines the primary Btrfs user-kernel ioctl ABI for subvolumes, snapshots, device management, scrub, balance, tree search, cloning/deduplication, quotas, send/receive, encoded I/O, feature flags, and shutdown.

## Important APIs/data structures
The ABI is organized around `BTRFS_IOCTL_MAGIC` and many `BTRFS_IOC_*` ioctl macros. Key structures include `btrfs_ioctl_vol_args` and `_v2` for names, file descriptors, device IDs, and subvolume IDs; `btrfs_qgroup_limit`, `btrfs_qgroup_inherit`, and quota ioctl args; scrub progress and args; device replace start/status wrappers; device and filesystem info structures; `btrfs_ioctl_feature_flags`; balance filter/progress/control structures; tree search keys, headers, and buffers; clone, defrag, dedupe, space-info, inode-path, logical-inode, device-stat, send, subvolume-info, rootref, encoded-I/O, and subvolume-wait argument structures.

## Control flow
User space prepares an ioctl argument structure, invokes the matching `BTRFS_IOC_*` command, and reads output fields documented by comments. Search ioctls iterate Btrfs key ranges; balance/scrub/device-replace ioctls start, pause, query, or cancel long-running kernel jobs; encoded read/write uses iovecs plus explicit compression/encryption metadata.

## Dependencies
The header includes `linux/types.h`, `linux/ioctl.h`, and `linux/fs.h`. It also uses UAPI annotations such as `__user`, fixed-width Linux types, and generic filesystem label ioctl aliases.

## Integration points
This is the main contract for `btrfs-progs`, backup/snapshot tools, filesystem monitors, dedupe utilities, and test suites. It integrates with the on-disk/search tree definitions in `linux/btrfs_tree.h` through tree-search output interpretation.

## Risks
The file is ABI-heavy: struct sizes, padding, unions, flexible arrays, and reserved fields must remain stable. Several ioctls multiplex command numbers with different operation directions, so caller/kernel mismatch can be subtle. Encoded writes require privileged, sector-aligned, correctly compressed data; invalid metadata can create later read failures. Deprecated or dangerous ioctls such as transaction start/end need careful handling by user tools.

## Test/build signals
Build signals include compiling `btrfs-progs` and UAPI header selftests. Runtime signals include ioctl smoke tests for fs info/dev info, tree-search iteration, subvolume lifecycle, scrub/balance status, quota operations, send stream generation, dedupe, and encoded read/write privilege and alignment checks.
