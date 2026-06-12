# Research: sources/linux/fs/xfs/scrub/dabtree.c

## Purpose
`dabtree.c` implements a generic scrub walker for XFS directory/attribute btrees. It verifies DA btree blocks, hash ordering, sibling links, owner fields, node depth, parent-to-child hash expectations, and dispatches leaf records to a caller callback.

## Important APIs/Data Structures
- `xchk_da_btree()` is the main DA btree traversal API.
- `xchk_da_process_error()`, `xchk_da_set_corrupt()`, and `xchk_da_set_preen()` provide DA-specific error and flag handling.
- `xchk_da_btree_hash()` checks monotonic hash order and parent hash bounds.
- `xchk_da_btree_buf_ops` multiplexes read/write/struct verification for leaf1 blocks and normal DA node/leaf blocks.
- `struct xchk_da_btree` is declared in `dabtree.h` and stores DA args, per-level hashes, max record counts, state paths, block limits, and private callback data.

## Control Flow
`xchk_da_btree()` skips shortform forks, initializes DA args and state, chooses address bounds based on data versus attr fork, then loads the root block at the lowest expected DA block. It walks explicitly through `state->path.blk[]`: leaf blocks call the scrub callback per entry; node blocks validate key hashes and descend through `before` pointers.

Each block load goes through `xchk_da_btree_block()`, which releases any old buffer, validates the DA pointer range, reads the buffer with custom verifier ops, checks CRC pad and owner, validates sibling pointers by shifting an alternate path, interprets block magic, checks node depth and record count, verifies DA header ownership, and compares the child's last hash with the parent key.

## Dependencies
The file depends on XFS DA btree, dir2, attr leaf, buffer verification, transactions, scrub common helpers, and tracepoints. Directory data fork bounds use `m_dir_geo`; attribute fork scanning is unbounded in DA block space.

## Integration Points
Directory scrub calls this walker with `xchk_dir_rec` for leaf records. Attribute scrubbers can call it for attribute fork btrees. The walker shares common scrub flag semantics with `common.c` and buffer verification through `xchk_buffer_recheck`.

## Risks
DA tree address spaces differ between directories and attributes, so incorrect `whichfork` bounds would produce false corruptions or missed bad pointers. Leaf1 is a directory-specific special case handled by verifier multiplexing; missing it would reject valid leaf-format directories. The walker stops on detected corruption to avoid following unsafe pointers.

## Test/Build Signals
Tests should cover shortform skips, leaf1 directories, leafn/node directories, attr leaf/node trees, bad sibling links, out-of-range DA pointers, wrong owner, hash disorder, bad parent hash, and excessive node depth. Tracepoints from `xchk_da_*` should show exact file fork offsets for failures.
