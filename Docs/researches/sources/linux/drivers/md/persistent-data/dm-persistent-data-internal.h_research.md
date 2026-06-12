# Research: sources/linux/drivers/md/persistent-data/dm-persistent-data-internal.h

## Purpose
This small internal header provides shared helpers for the persistent-data implementation. Its only helper hashes metadata block numbers for fixed-size hash tables.

## Important APIs/data structures
`dm_hash_block(dm_block_t b, unsigned int hash_mask)` multiplies the low 32 bits of a block number by a large prime and masks the result. It returns an index suitable for power-of-two hash tables.

## Control flow
The function is a pure inline helper. Callers pass a block number and mask; no state is read or modified.

## Dependencies
It includes `dm-block-manager.h` for `dm_block_t`. No other listed file dependency is introduced.

## Integration points
`dm-transaction-manager.c` uses it to bucket shadowed block records. `dm-space-map-common.c` uses it for index-entry cache hashing.

## Risks
Only the low 32 bits of `dm_block_t` feed the multiplication, so very large devices with similar low bits can collide more often. The helper assumes callers provide a suitable mask, typically `size - 1`.

## Test/build signals
Build coverage comes from transaction-manager and space-map-common users. Unit-level checks would verify stable distribution for expected masks and correct bounds for returned indexes.
