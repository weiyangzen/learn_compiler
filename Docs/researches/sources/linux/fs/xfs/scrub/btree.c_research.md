# Research: sources/linux/fs/xfs/scrub/btree.c

## Purpose
`btree.c` implements the generic XFS scrub walker for regular XFS btrees. It verifies btree operation errors, block pointers, sibling links, key ordering, record ordering, parent key coverage, minimum record counts, and ownership cross-references before dispatching each leaf record to a caller-provided scrub function.

## Important APIs/Data Structures
- `xchk_btree()` is the main traversal API. It receives an `xfs_btree_cur`, an `xchk_btree_rec_fn`, owner metadata, and caller private data.
- `xchk_btree_process_error()` and `xchk_btree_xref_process_error()` translate verifier/I/O failures into scrub flags while preserving fatal runtime errors.
- `xchk_btree_set_corrupt()`, `xchk_btree_xref_set_corrupt()`, and `xchk_btree_set_preen()` centralize flag setting and tracing for btree-specific findings.
- `struct xchk_btree` comes from `btree.h` and stores the cursor, scrub callback, owner info, last record/key state, and a deferred block owner check list.
- Local `struct check_owner` records buffer disk addresses for later owner validation when scanning bnobt or rmapbt, avoiding self-cross-reference cursor disruption.

## Control Flow
`xchk_btree()` allocates a heap-sized `struct xchk_btree`, initializes the root pointer from the cursor, validates and loads the root, then performs an explicit depth-first walk using `cur->bc_levels[level].ptr`. Leaf records are checked by `xchk_btree_rec()` and then passed to the callback. Interior keys are checked by `xchk_btree_key()`, and child pointers are validated before descending.

Each loaded block flows through `xchk_btree_get_block()`, which calls `xfs_btree_lookup_get_block`, verifies block structure, rechecks the buffer verifier, checks minrecs, validates owner metadata, checks sibling pointers, and compares block keys with parent keys. At the end, deferred owner checks are processed and the scratch context is freed.

## Dependencies
This file depends on core btree cursor operations (`xfs_btree_*`), buffer verification, scrub flag helpers from `common.c`, AG cross-reference helpers, rmap/space ownership checks, tracing, and kernel allocation/list primitives. It is generic across inode-rooted and AG btrees and handles overlapping btree geometries through high-key checks.

## Integration Points
Specific scrubbers for inode bmaps, allocation btrees, inode btrees, rmap, refcount, and similar structures call `xchk_btree()` with type-specific record validators. The owner checks integrate with AG setup in `common.c`; tracepoints integrate with scrub diagnostics; `xchk_buffer_recheck()` guards against stale or corrupted in-memory buffers.

## Risks
Traversal mutates cursor level pointers directly, so record callbacks must not invalidate the active cursor unexpectedly. Cyclic or corrupt btrees can force repeated buffer access, so the code relies on transactions and verifier error handling to avoid deadlocks and bad dereferences. Owner checks are deliberately deferred for bnobt/rmapbt self-scans; mistakes there could hide ownership inconsistencies or corrupt the active cursor.

## Test/Build Signals
Build coverage requires `CONFIG_XFS_FS` with online scrub support. Useful runtime signals include scrub tracepoints for btree operation errors, corrupt btree levels, deferred owner checks, and buffer verifier failures. Functional tests should exercise inode-rooted bmaps, AG btrees, overlapping-key btrees, CRC failures, bad sibling links, key order failures, and bnobt/rmapbt self-cross-reference paths.
