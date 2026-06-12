# Research: sources/linux/fs/xfs/xfs_itable.h

## Purpose
This header defines the in-memory bulk inode request object and declares bulkstat and inumbers APIs used by XFS ioctl handlers.

## Important APIs and Data Structures
The central structure is `struct xfs_ibulk`, containing mount, idmap, userspace buffer pointer, starting inode cursor, requested and returned counts, bulk flags, and inode-walk flags. It defines `XFS_IBULK_NREXT64`, `XFS_IBULK_METADIR`, `xfs_ibulk_advance`, formatter callback types `bulkstat_one_fmt_pf` and `inumbers_fmt_pf`, and declarations for `xfs_bulkstat_one`, `xfs_bulkstat`, `xfs_bulkstat_to_bstat`, `xfs_inumbers`, and `xfs_inumbers_to_inogrp`.

## Control Flow
The only inline control flow is `xfs_ibulk_advance`, which advances the user output pointer by a record size, increments `ocount`, and returns `-ECANCELED` when the output buffer reaches `icount`. The remaining logic is implemented in `xfs_itable.c`.

## Dependencies
The header depends on XFS mount, inode number, bulkstat, bstat, inumbers, and inogrp types, plus mount idmap and userspace pointer annotations from the Linux kernel environment.

## Integration Points
Native and compat ioctl handlers initialize `struct xfs_ibulk` and pass formatter callbacks to `xfs_itable.c`. The `iwalk_flags` field passes `XFS_IWALK_SAME_AG` through to inode walking. Formatter callbacks use `xfs_ibulk_advance` to maintain output cursor state uniformly.

## Risks
The `-ECANCELED` convention is part of the bulk iteration protocol; formatters must preserve it as a successful full-buffer stop rather than a hard error. Mis-sizing the byte increment would desynchronize userspace output buffers. The flags must stay aligned with ioctl request flags.

## Test and Build Signals
Build signals include successful compilation of `xfs_itable.c`, `xfs_ioctl.c`, and `xfs_ioctl32.c`. Runtime signals include correct bulkstat/inumbers output counts, cursor advancement, AG-scoped walks, 64-bit extent count reporting, and metadata directory inclusion when requested.
