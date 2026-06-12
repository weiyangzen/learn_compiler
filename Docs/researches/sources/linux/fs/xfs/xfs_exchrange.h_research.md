# Research: sources/linux/fs/xfs/xfs_exchrange.h

## Purpose
This header declares the XFS range exchange interface used by ioctl code and lower-level exchange-map helpers. It centralizes private exchange flags, the in-kernel request structure, and helper prototypes for locking and reservation estimation.

## Important APIs and Data Structures
- `struct xfs_exchrange` describes a two-file byte-range exchange, including file pointers, offsets, length, public and private flags, and file2 metadata for freshness checks.
- `XFS_EXCHANGE_RANGE_PRIV_FLAGS` groups internal-only flag bits for timestamp update and file2 freshness validation.
- `xfs_ioc_exchange_range`, `xfs_ioc_start_commit`, and `xfs_ioc_commit_range` are ioctl-facing entry points.
- `xfs_exchrange_ilock`, `xfs_exchrange_iunlock`, and `xfs_exchrange_estimate` expose shared inode-locking and reservation-estimation helpers.

## Control Flow
The header itself has no executable control flow. Its declarations support a flow where ioctl handlers translate userspace exchange or commit requests into `struct xfs_exchrange`, then the implementation prepares the files, validates freshness if requested, estimates work through `struct xfs_exchmaps_req`, and performs mapping exchange under inode locks.

## Dependencies
The header forward-declares `struct xfs_exchmaps_req` and refers to `struct file`, `struct xfs_trans`, `struct xfs_inode`, `loff_t`, `u64`, `u32`, and `struct timespec64`, which are supplied by kernel and XFS headers included before this file.

## Integration Points
The ioctl prototypes are consumed by the XFS ioctl layer. The lock and estimate helpers are integration points for exchange-map code that needs consistent two-inode locking without re-encoding the lock ordering logic.

## Risks
The private flags occupy high bits of the 64-bit flag word and must not collide with userspace-visible `XFS_EXCHANGE_RANGE_*` flags. Callers must not pass private flags from userspace unchecked. The freshness fields in `struct xfs_exchrange` are meaningful only when the private freshness flag is set.

## Test and Build Signals
Build coverage should confirm all prototypes match `xfs_exchrange.c` and the ioctl dispatch callers. ABI-sensitive tests should ensure private flags are never exposed as accepted userspace bits and that commit-range freshness snapshots are interpreted consistently.
