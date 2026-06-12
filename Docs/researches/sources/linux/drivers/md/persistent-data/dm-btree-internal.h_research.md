# Research: sources/linux/drivers/md/persistent-data/dm-btree-internal.h

## Purpose
This internal header shares btree node layout and helper interfaces between the btree core, removal logic, and spine implementation. It is not the public btree API.

## Important APIs/data structures
`enum node_flags` distinguishes internal and leaf nodes. `struct node_header` stores checksum, flags, physical block number, entry count, capacity, and value size. `struct btree_node` stores sorted `__le64` keys followed by packed values. `ro_spine` and `shadow_spine` model rolling read locks and copy-on-write update paths.

## Control flow
Btree implementations use `bn_read_lock` for validated reads and `shadow_step` for mutable traversal. Inline accessors `key_ptr`, `value_base`, `value_ptr`, and `value64` calculate node storage offsets. `lower_bound` performs node-local key search.

## Dependencies
The header depends on `dm-btree.h`, plus transaction-manager and block-manager types included transitively.

## Integration points
It is consumed by `dm-btree.c`, `dm-btree-remove.c`, `dm-btree-spine.c`, and `dm-space-map-common.c` for overwrite-leaf access.

## Risks
The packed disk layout requires correct alignment and endian handling. Internal and leaf value semantics differ: internal values are block references, leaf values use caller-provided value callbacks. Misusing spines can leak locks or mutate unshadowed blocks.

## Test/build signals
Build signals include successful compilation of all btree implementation files. Runtime signals include checksum validation, node capacity checks, insert/remove correctness, and sparse/endian annotation cleanliness.
