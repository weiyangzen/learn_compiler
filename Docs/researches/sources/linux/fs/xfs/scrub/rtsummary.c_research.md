# Research: sources/linux/fs/xfs/scrub/rtsummary.c

## Purpose
This file scrubs realtime summary metadata by recomputing summary counters from the realtime bitmap into an xfile and comparing that computed image with the ondisk summary file.

## Important APIs/Data Structures
Entry points are `xchk_setup_rtsummary`, `xchk_rtsummary`, and shared helper `xfsum_copyout`. The scrub context buffer is `struct xchk_rtsummary`, which stores geometry, realtime allocation args, scratch words, and repair reservation fields. Local xfile helpers load and store `union xfs_suminfo_raw` values.

## Control Flow
Setup allocates the flexible summary context, initializes the rtgroup, optionally runs repair setup, creates an xfile sized for the summary, allocates a transaction, installs the live summary inode, attaches quotas, locks realtime bitmap metadata, and computes stable geometry. Scrub checks superblock and mount summary geometry, validates summary inode size, verifies metadata inode forks, computes a fresh summary by walking all free rtbitmap records, and compares every ondisk summary block with the xfile image. A corrupt rtbitmap encountered during compute is reported as corruption of the bitmap inode.

## Dependencies
The file depends on realtime bitmap query APIs, bmap mapping checks, xfile scratch storage, rtgroup locking, summary buffer reads, and repair setup declarations. The actual repair implementation is outside the listed files and is treated as an external dependency.

## Integration Points
Rtsummary scrub depends directly on rtbitmap correctness. `xfsum_copyout` is exported for repair code that needs to write the computed summary image into replacement buffers.

## Risks
Summary correctness is derived from the bitmap; if the bitmap is corrupt, this scrubber must avoid blaming the summary. File extent validation must catch holes, unwritten extents, and mappings past EOF before comparing raw contents.

## Test/Build Signals
Signals include inode corruption for geometry or size mismatch, file-block corruption for bad mappings or content mismatch, and xref-style bitmap corruption when bitmap-derived computation fails with `-EFSCORRUPTED`.
