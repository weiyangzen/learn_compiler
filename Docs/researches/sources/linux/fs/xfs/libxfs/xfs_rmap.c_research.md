# Research: sources/linux/fs/xfs/libxfs/xfs_rmap.c

## Purpose
`xfs_rmap.c` implements reverse mapping record lookup, validation, insertion, deletion, mapping, unmapping, unwritten conversion, deferred intent processing, owner counting, and query helpers. Reverse mappings describe which owner owns each physical extent and are used by allocation, file mapping, reflink, recovery, scrub, and repair workflows.

## Important APIs and Data Structures
- Primitive APIs: `xfs_rmap_lookup_le`, `xfs_rmap_lookup_eq`, `xfs_rmap_insert`, `xfs_rmap_delete`, `xfs_rmap_update`, and `xfs_rmap_get_rec`.
- Record conversion and validation: `xfs_rmap_btrec_to_irec`, `xfs_rmap_check_irec`, `xfs_rtrmap_check_irec`, and `xfs_rmap_compare`.
- Mutation engines: `xfs_rmap_map`, `xfs_rmap_unmap`, `xfs_rmap_convert`, plus shared-overlap variants `xfs_rmap_map_shared`, `xfs_rmap_unmap_shared`, and `xfs_rmap_convert_shared`.
- Deferred operation entry points: `xfs_rmap_finish_one`, `__xfs_rmap_finish_intent`, `xfs_rmap_map_extent`, `xfs_rmap_unmap_extent`, `xfs_rmap_convert_extent`, `xfs_rmap_alloc_extent`, and `xfs_rmap_free_extent`.
- Query APIs: `xfs_rmap_query_range`, `xfs_rmap_query_all`, `xfs_rmap_has_records`, `xfs_rmap_count_owners`, and `xfs_rmap_has_other_keys`.
- `struct xfs_rmap_intent` carries deferred update state. `struct xfs_rmap_matches` reports owner and non-owner matches for a physical range. Static `XFS_RMAP_OINFO_*` constants define common metadata owners.

## Control Flow
Simple map operations unpack owner information, look for mergeable left and right neighbors, and either extend a neighbor, merge both sides, or insert a new record. Simple unmap operations locate the covering record, validate owner and unwritten state, then delete, trim the left/right side, or split one record into two. Conversion toggles unwritten state through a state machine driven by filling and contiguity bits, allowing full-record updates, neighbor merges, or splitting a middle section.

For reflink data-fork records, overlapping physical mappings are possible, so the shared variants use range lookups and delete-plus-insert patterns when key fields change. Deferred finish first ensures the cursor belongs to the correct AG or realtime group, initializes the needed cursor and locks, converts file mapping state to owner info, calls `__xfs_rmap_finish_intent`, then emits live update hooks if configured.

## Dependencies
The file depends on generic and overlapping btree operations, rmap btree cursor constructors, realtime rmap cursors, transaction/defer infrastructure, AG freelist fixing, inode fork classification, tracepoints, feature checks, and health marking. Within this work item it pairs with `xfs_rmap.h` for owner packing and intent declarations and with `xfs_rmap_btree.c` for btree cursor behavior.

## Integration Points
Allocation and free code can call `xfs_rmap_alloc` and `xfs_rmap_free` immediately with an AGF buffer. File mapping code queues deferred intents through the public extent wrappers. Refcount CoW staging calls `xfs_rmap_alloc_extent` and `xfs_rmap_free_extent` for CoW owner records. Scrub/repair logic can query ranges, count owners, and detect conflicting non-owner records. Optional live hooks observe committed reverse-map updates.

## Risks
The most complex risk is preserving key ordering in an overlapping btree when physical, owner, offset, and flags interact. Shared reflink records require range queries because adjacent btree records may belong to different owners. Owner validation has special cases for growfs null-owner frees and unknown-owner EFI recovery, so overly strict checks could break recovery while overly loose checks could hide corruption. Conversion state bits cover many combinations; impossible cases rely on assertions. Realtime rmap validation disallows attr fork and bmbt flags and has tighter metadata-owner rules.

## Test and Build Signals
Build signals include rmapbt-enabled and realtime-rmap configurations, optional live hooks, and the intent cache lifecycle. Behavioral tests should cover map/unmap exact match, left trim, right trim, middle split, merge-left, merge-right, merge-both, unwritten conversion cases, reflink shared overlap cases, owner counting, unknown-owner recovery frees, realtime mappings, and `XFS_ERRTAG_RMAP_FINISH_ONE` error injection.
