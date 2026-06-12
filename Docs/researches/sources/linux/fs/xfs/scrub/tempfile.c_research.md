# Research: sources/linux/fs/xfs/scrub/tempfile.c

## Purpose
This file manages hidden temporary files used by online repair to stage rebuilt metadata before atomic exchange. It creates unlinkable private inodes, moves temp files into or out of metadata-directory accounting, manages lock state, preallocates and writes mapped blocks, prepares exchange-map transactions, swaps contents, and identifies repair temp files.

## Important APIs/data structures
Major APIs include `xrep_tempfile_create`, `xrep_tempfile_rele`, lock helpers (`xrep_tempfile_iolock_nowait`, `xrep_tempfile_ilock`, `xrep_tempfile_ilock_both`, and unlock variants), data helpers (`xrep_tempfile_prealloc`, `xrep_tempfile_copyin`, `xrep_tempfile_set_isize`, `xrep_tempfile_copyout_local`), and exchange helpers (`xrep_tempexch_trans_reserve`, `xrep_tempexch_trans_alloc`, `xrep_tempexch_contents`). `struct xrep_tempexch` carries `xfs_exchmaps_req`.

## Control flow
Creation allocates root-owned dquots, starts an inode-create transaction, allocates and initializes an unlinkable tmpfile, marks it private, optionally initializes directory or symlink contents, attaches dquots, places it on the unlinked list, commits, and finishes VFS inode setup. Preallocation scans mappings and converts holes/unwritten extents to written zeroed extents. Copy-in walks file blocks, gets buffers for mapped blocks, calls a caller-provided preparation callback, queues delayed writes, and flushes periodically. Exchange setup estimates block/quota needs and then `xfs_exchange_mappings` commits content replacement.

## Dependencies
The code depends on inode creation, quota, bmap, transaction, defer, symlink, directory, metadata-directory, exchange-range, xfile, and trace infrastructure. It also relies on `struct xfs_scrub` lock flags to mirror actual inode lock state.

## Integration points
Repair modules such as symlink and rtsummary call these helpers to create staging files and commit rebuilt data. `scrub.c` always calls `xrep_tempfile_rele` during teardown. `trace.h` defines temp file creation/prealloc/copyin tracepoints.

## Risks
Lock ordering is delicate: some helpers poll trylocks to avoid deadlocks while another inode is locked. Temp files live on the unlinked list, so rebuilt contents must be exchanged before release. Metadir transitions require quota and `XFS_IRECOVERY` handling. Exchange estimates must account for local-format forks and quota deltas.

## Test/build signals
Requires online repair. Useful signals include temp inode creation/removal without leaks, clean lockdep runs, successful preallocation/copy-in over multi-block ranges, exchange of local and extent forks, correct `xrep_is_tempfile` results, and clean teardown on injected errors.
