# Research: sources/linux/fs/xfs/libxfs/xfs_refcount_btree.c

## Purpose
`xfs_refcount_btree.c` implements the per-AG refcount btree cursor operations, block verifiers, root updates, block allocation/free accounting, staged-tree commit, max-record calculations, max-height calculations, reserve accounting, and cursor cache lifecycle for reflink refcount metadata.

## Important APIs and Data Structures
- `xfs_refcountbt_ops` is the generic btree operation table for the refcount btree.
- `xfs_refcountbt_buf_ops` verifies refcount btree buffers during read/write and CRC update.
- `xfs_refcountbt_init_cursor` allocates and initializes a cursor for a per-AG refcount tree.
- `xfs_refcountbt_commit_staged_btree` installs a rebuilt staged root into the AGF.
- `xfs_refcountbt_maxrecs`, `xfs_refcountbt_maxlevels_ondisk`, `xfs_refcountbt_compute_maxlevels`, `xfs_refcountbt_calc_size`, `xfs_refcountbt_max_size`, and `xfs_refcountbt_calc_reserves` provide geometry and reservation calculations.
- `xfs_refcountbt_cur_cache` stores sized btree cursors created and destroyed by the cache lifecycle functions.

## Control Flow
Generic btree code calls this file through `xfs_refcountbt_ops`. Root changes update `agf_refcount_root` and `agf_refcount_level`, and block allocation/free adjusts `agf_refcount_blocks` while using metadata reservation and refcount rmap owner information. Record/key callbacks encode refcount domains into the startblock and compute high keys as inclusive physical ranges. Verification checks magic, reflink feature availability, v5 AG btree headers, tree level bounds, and block record counts.

## Dependencies
The file depends on generic btree and staged-btree infrastructure, AGF allocation/logging helpers, reflink feature checks, refcount record encoding from `xfs_refcount.h`, and rmap owner constants from `xfs_rmap.h`. It also depends on AG health/sick masks and mount-level record geometry arrays.

## Integration Points
`xfs_refcount.c` obtains cursors from `xfs_refcountbt_init_cursor` for all AG refcount mutations. Online repair can stage a replacement tree and commit it through `xfs_refcountbt_commit_staged_btree`. Filesystem mount/setup code calls the maxlevel and cursor-cache routines, while AG reservation setup calls `xfs_refcountbt_calc_reserves`.

## Risks
The btree block allocator must keep AGF refcount block accounting synchronized with actual block allocation and freeing. Verifier level checks must account for online repair's temporary replacement height or valid repair work can be rejected. Record ordering is only by encoded startblock, so domain encoding must remain consistent with lookup code. Reserve calculations are intentionally broad and affect how much AG metadata space is withheld.

## Test and Build Signals
Build coverage should include reflink-enabled configurations and staged btree support. Useful tests include mounting reflink filesystems, forcing refcount btree splits and frees, checking verifier rejection of bad magic/level/CRC, rebuilding a staged refcount tree, and comparing reserve calculations for AGs with and without an internal log.
