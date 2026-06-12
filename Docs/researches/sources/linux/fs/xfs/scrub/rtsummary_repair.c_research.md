# Research: sources/linux/fs/xfs/scrub/rtsummary_repair.c

## Purpose
This file repairs the XFS realtime summary metadata file by constructing a replacement in the scrub temporary file and atomically exchanging its data fork with the live rtsummary inode. It is used only when online repair can rebuild realtime summary contents from the scrub-generated in-memory summary.

## Important APIs/data structures
The public entry points are `xrep_setup_rtsummary` and `xrep_rtsummary`. `xrep_setup_rtsummary` creates a regular temporary file and inflates `struct xchk_rtsummary::resblks` for a complete replacement summary plus worst-case bmap btree overhead. `xrep_rtsummary_prep_buf` is the block callback used by `xrep_tempfile_copyin`; it copies summary words out of the scrub buffer with `xfsum_copyout`, installs realtime summary buffer ops, fills rtgroup-format headers when present, and marks buffers as `XFS_BLFT_RTSUMMARY_BUF`.

## Control flow
Setup creates the temp file and computes reservation blocks from `mp->m_rsumblocks`. Repair rejects filesystems without rmapbt or atomic exchange support, skips if the observed rtbitmap size disagrees with the superblock, repairs metadata inode forks first, try-locks the temp inode, joins both inodes to the transaction, preallocates the full summary range, copies generated summary blocks into the temp file, sets temp file size, reserves exchange resources, exchanges contents, updates incore summary sizing/cache state, and reaps the old data fork from the temp inode.

## Dependencies
The code depends on XFS realtime state (`m_rsumblocks`, `m_rsumlevels`, `rtg_rsum_cache`), summary scrub state from `scrub/rtsummary.h`, temp file helpers from `tempfile.c`, exchange helpers from `tempexch.h`, repair/reap helpers, realtime buffer verifiers, and `xfs_bmbt_calc_size` for reservation sizing.

## Integration points
`scrub.c` dispatches this as the repair function for `XFS_SCRUB_TYPE_RTSUM`. It expects setup to have run through `xchk_setup_rtsummary` and to have placed `struct xchk_rtsummary` in `sc->buf`.

## Risks
The repair relies on correct precomputed summary data and cannot request more reservation after dirtying the transaction while holding the rtsummary ILOCK. Header initialization differs for rtgroups and legacy realtime files. A stale `rtg_rsum_cache` must be invalidated, and old blocks must be reaped only after a successful exchange.

## Test/build signals
Build coverage requires `CONFIG_XFS_RT` and online repair support. Runtime signals are `-EOPNOTSUPP` for missing rmapbt or exchange-range support, successful `xrep_tempfile_copyin`/`xrep_tempexch_contents`, and clean post-repair rtsummary scrub results.
