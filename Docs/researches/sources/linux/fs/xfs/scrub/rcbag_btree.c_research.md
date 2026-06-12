# Research: sources/linux/fs/xfs/scrub/rcbag_btree.c

## Purpose
This file defines the in-memory btree operations backing the refcount bag abstraction.

## Important APIs/Data Structures
It defines btree cursor cache state, `rcbagbt_mem_ops`, `rcbagbt_mem_buf_ops`, and public helpers from `rcbag_btree.h`: `rcbagbt_mem_cursor`, `rcbagbt_mem_init`, `rcbagbt_maxrecs`, `rcbagbt_maxlevels_possible`, `rcbagbt_calc_size`, cursor cache init/destroy, lookup, get, update, and insert.

## Control Flow
Btree operation callbacks translate between rcbag records and generic XFS btree keys/records, compare keys by startblock then blockcount, verify memory btree blocks, and configure generic xfbtree allocation/free callbacks. Public cursor helpers allocate a memory btree cursor over an `xfbtree`. Lookup loads rmap startblock/blockcount into the cursor record and performs an equal lookup; get/update/insert wrap generic btree operations with `struct rcbag_rec` copies.

## Dependencies
The file depends on generic XFS btree code, in-memory `xfbtree`, buffer memory support, verifier helpers, and the rcbag record/key definitions.

## Integration Points
`rcbag.c` uses these helpers for every bag mutation and traversal. The cache init/destroy functions integrate with module or filesystem scrub initialization for cursor allocation.

## Risks
Ordering comparison must match record insertion and lookup or the bag will lose multiplicity information. Verifier sizing depends on `RCBAG_BLOCK_LEN` and `XFBNO_BLOCKSIZE`; miscalculation can corrupt the in-memory tree. CRC checks are intentionally skipped for speed, so structural verification matters.

## Test/Build Signals
Build depends on `CONFIG_XFS_BTREE_IN_MEM`. Runtime verification comes from btree verifier failures, cursor cache allocation failure, and generic btree operation return codes.
