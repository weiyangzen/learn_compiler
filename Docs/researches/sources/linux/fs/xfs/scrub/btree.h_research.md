# Research: sources/linux/fs/xfs/scrub/btree.h

## Purpose
`btree.h` declares the generic btree scrub interface and the per-walk state used by `btree.c`. It lets specialized scrubbers reuse one traversal engine while supplying their own leaf record validator.

## Important APIs/Data Structures
- `xchk_btree_process_error()` and `xchk_btree_xref_process_error()` expose btree-aware operational error handling.
- `xchk_btree_set_corrupt()`, `xchk_btree_set_preen()`, and `xchk_btree_xref_set_corrupt()` expose btree-specific scrub flag marking.
- `typedef xchk_btree_rec_fn` is the callback signature for validating leaf records.
- `struct xchk_btree_key` stores a key plus a validity bit for cross-block key ordering checks.
- `struct xchk_btree` holds caller-provided scrub state (`sc`, `cur`, callback, owner info, private pointer) and internal traversal state (`lastrec`, deferred owner list, variable-length `lastkey[]`).
- `xchk_btree_sizeof()` calculates the variable-size allocation for one less key tracker than the number of btree levels.

## Control Flow
Callers allocate no state themselves; they call `xchk_btree()`, which allocates a `struct xchk_btree` sized by `xchk_btree_sizeof(cur->bc_nlevels)`. The callback receives a pointer to this state and a leaf record so it can use shared scrub context and private data.

## Dependencies
The header depends on `struct xfs_scrub`, `struct xfs_btree_cur`, `union xfs_btree_rec`, `union xfs_btree_key`, owner info, and kernel list primitives from included compilation units. It is intentionally only a declaration layer and does not include the full implementations.

## Integration Points
All btree-based scrubbers include this header to share traversal and error handling. The `private` field provides a narrow integration channel for per-scrubber state without expanding the generic walker ABI.

## Risks
`lastkey[]` must remain the final member because `xchk_btree_sizeof()` uses flexible-array sizing. Callers must pass a valid cursor with a sensible `bc_nlevels`; the implementation rejects absurdly large state, but a bad cursor still risks meaningless results.

## Test/Build Signals
Compile signals include successful inclusion from all btree scrubber translation units and no mismatches in `xchk_btree_rec_fn`. Runtime signals are indirect through `btree.c` users: traversal should call record callbacks in sorted order and preserve private context.
