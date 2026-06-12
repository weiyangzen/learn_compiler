# Research: sources/linux/drivers/md/dm-cache-block-types.h

## Purpose
`dm-cache-block-types.h` defines type-safe block identifiers for dm-cache code. It helps sparse and reviewers distinguish origin-device blocks, cache-device blocks, and discard-bitset blocks instead of passing raw integers interchangeably.

## Important APIs and Data Structures
The file defines `dm_oblock_t` for origin block indexes, `dm_cblock_t` for cache block indexes, and `dm_dblock_t` for discard bitset indexes. Inline conversion helpers include `to_oblock`, `from_oblock`, `to_cblock`, `from_cblock`, `to_dblock`, and `from_dblock`. `dm_oblock_t` and `dm_dblock_t` are based on `dm_block_t`; `dm_cblock_t` is based on `uint32_t`.

## Control Flow
There is no runtime control flow beyond inline casts. The helpers explicitly use `__force` to convert to and from `__bitwise` typedefs, making intentional boundary crossings visible in code.

## Dependencies
The header includes `persistent-data/dm-block-manager.h` for `dm_block_t` and relies on Linux sparse annotations such as `__bitwise` and `__force`.

## Integration Points
These types appear throughout the cache policy, background tracker, metadata, and SMQ files. Metadata packs and unpacks origin blocks, SMQ hashes origin blocks and infers cache blocks, and policy work carries both origin and cache block identifiers.

## Risks
The type system is compile-time guidance, not runtime validation. `dm_cblock_t` is only 32 bits, so code converting from larger block counts must ensure values fit. Misusing `from_*` and `to_*` can still force incorrect conversions if a caller bypasses the intended distinction.

## Test and Build Signals
Build signals include sparse or compiler coverage that catches accidental mixing of block index spaces. Functional tests indirectly validate these helpers by exercising mapping load, insert, remove, promotion, demotion, and discard paths that convert between typed and raw indices.
