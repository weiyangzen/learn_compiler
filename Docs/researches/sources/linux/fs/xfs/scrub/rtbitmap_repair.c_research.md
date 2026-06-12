# Research: sources/linux/fs/xfs/scrub/rtbitmap_repair.c

## Purpose
This file repairs realtime bitmap file contents and geometry. It reconstructs free-space bits from the realtime rmapbt, writes a replacement bitmap through a temporary file, exchanges file contents, and reaps old blocks.

## Important APIs/Data Structures
Entry points are `xrep_setup_rtbitmap` and `xrep_rtbitmap`. The code uses `struct xchk_rtbitmap` repair fields, xfile word helpers (`xfbmp_load`, `xfbmp_store`, `xfbmp_copyin`, `xfbmp_copyout`), `xrep_tempexch`, and temporary-file helpers.

## Control Flow
Setup creates a temporary file and xfile scratch image and expands transaction reservation for a full replacement bitmap plus bmbt overhead. Repair requires rtrmapbt and exchange-range support. It repairs metadata inode forks, converts unwritten bitmap extents, fixes geometry fields and inode size, flushes busy extents, and reconstructs the bitmap by walking rtrmap records. Gaps between rmap records are converted to aligned realtime extents and marked free in the scratch xfile. A temp file is preallocated, scratch bitmap blocks are copied into it with correct buffer headers, the temp file size is set, contents are exchanged with the real rtbitmap inode, and old data fork blocks are reaped.

## Dependencies
The repair depends on realtime rmapbt, optional realtime refcount checks, xfile, temporary files, exchange mappings, bmap conversion, busy extent flushing, and common metadata inode repair helpers.

## Integration Points
Called from `xrep_rtbitmap` repair operation after `xchk_setup_rtbitmap` has allocated `struct xchk_rtbitmap`. Its output feeds rtsummary scrub/repair because the summary is computed from the bitmap.

## Risks
The rmap-derived free gaps must align exactly to realtime extent boundaries. Shared or CoW staging records in gaps are treated as corruption. The repair cannot proceed without atomic exchange support. Incorrect buffer header preparation can corrupt rtbitmap blocks on rtgroup-enabled filesystems.

## Test/Build Signals
Expected unsupported returns include missing rtrmapbt or exchange-range support. Success requires a follow-up scrub to verify geometry, written extents, and bitmap/rmap consistency.
