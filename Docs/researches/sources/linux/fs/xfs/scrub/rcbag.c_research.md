# Research: sources/linux/fs/xfs/scrub/rcbag.c

## Purpose
This file implements a refcount bag: an in-memory multiset of reverse-mapping extents used while reconstructing refcount information.

## Important APIs/Data Structures
`struct rcbag` stores the mount, an in-memory `xfbtree`, and total item count. Public APIs are `rcbag_init`, `rcbag_free`, `rcbag_add`, `rcbag_count`, `rcbag_next_edge`, `rcbag_remove_ending_at`, and `rcbag_dump`. Records are `struct rcbag_rec` from `rcbag_btree.h`, keyed by startblock and blockcount with a refcount.

## Control Flow
Initialization allocates the bag and initializes an in-memory rcbag btree. Adding an rmap looks up an equal record, increments its bag refcount if present, or inserts a new record otherwise, then commits the in-memory btree transaction and increments total item count. `rcbag_next_edge` scans all records to find the next block boundary where the current aggregate refcount can change. `rcbag_remove_ending_at` walks records in reverse and deletes all whose end block equals the requested boundary.

## Dependencies
The file depends on in-memory btree support, `rcbag_btree.c`, XFS rmap records, scrub allocation flags, and xfbtree transaction commit/cancel helpers.

## Integration Points
Refcount repair code can use this bag while sweeping sorted rmaps to determine sharing counts and transition edges without holding all state in a flat list.

## Risks
The `nr_items` field counts multiplicity, not necessarily distinct btree records. Corruption-style errors are returned if btree lookup/delete invariants fail. All mutation paths must commit or cancel the xfbtree transaction consistently.

## Test/Build Signals
Build requires `CONFIG_XFS_BTREE_IN_MEM` support through the btree layer. Runtime diagnostic signal is `rcbag_dump`, which prints bag records with startblock, blockcount, and refcount.
