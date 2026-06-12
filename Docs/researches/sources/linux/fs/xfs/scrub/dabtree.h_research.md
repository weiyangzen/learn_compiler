# Research: sources/linux/fs/xfs/scrub/dabtree.h

## Purpose
`dabtree.h` declares the shared directory/attribute btree scrub interface and traversal state for `dabtree.c`. It lets directory and attribute scrubbers reuse DA tree walking and hash validation.

## Important APIs/Data Structures
- `struct xchk_da_btree` stores `xfs_da_args`, per-depth hash and maxrec tracking arrays, DA state, scrub context, caller private data, expected low/high DA block bounds, and current tree level.
- `typedef xchk_da_btree_rec_fn` is the callback signature for leaf-level record scrubbing.
- `xchk_da_process_error`, `xchk_da_set_corrupt`, `xchk_da_set_preen`, `xchk_da_btree_hash`, and `xchk_da_btree` are exported to DA scrubbers.

## Control Flow
Callers invoke `xchk_da_btree(sc, whichfork, callback, private)`. The walker creates and owns the `struct xchk_da_btree` instance, then calls the callback for each leaf record with access to traversal state and private data.

## Dependencies
The header depends on XFS DA state, DA args, hash and block-number types, scrub context, and directory/attribute constants such as `XFS_DA_NODE_MAXDEPTH`.

## Integration Points
`dir.c` includes this header for directory leaf validation. Attribute scrub code can use the same callback model. The private pointer offers per-scrubber state without changing the generic interface.

## Risks
The header currently declares `xchk_da_set_preen` twice, which is harmless for identical prototypes but signals a minor declaration duplication. Callers must pass the correct fork and callback because DA address bounds and leaf interpretation differ by fork.

## Test/Build Signals
Compilation catches callback signature mismatches. Runtime coverage is provided by DA tree scrubbers validating directories and attributes through `xchk_da_btree()`.
