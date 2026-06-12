# Research: sources/linux/drivers/md/dm-pcache/segment.h

## Purpose
`segment.h` defines the generic segment metadata and addressing types used by dm-pcache, along with inline helpers for segment info flags, type encoding, and position advancement.

## Important APIs/Data Structures
- `struct pcache_segment_info` is the persistent per-segment header containing `pcache_meta_header`, flags, and `next_seg`.
- `PCACHE_SEG_INFO_FLAGS_HAS_NEXT` marks linked segment chains.
- `PCACHE_SEG_INFO_FLAGS_TYPE_MASK` encodes segment type bits; `PCACHE_SEGMENT_TYPE_CACHE_DATA` is the cache-data type.
- `struct pcache_segment_pos` tracks a segment plus offset.
- `struct pcache_segment` stores cache device pointer, data pointer, data size, segment id, and segment info pointer.
- `segment_info_has_next()`, `segment_info_set_type()`, `segment_info_get_type()`, and `segment_pos_advance()` are inline utilities.

## Control Flow
The header defines small operations used by implementation files: initialization assigns a type into `pcache_segment_info.flags`, chain traversal tests the has-next bit, and segment-position users advance offsets after bounds checking with `BUG_ON()`.

## Dependencies
It includes Linux bio and bitfield helpers plus `pcache_internal.h` for metadata headers. It forward-uses `struct pcache_cache_dev` through `struct pcache_segment` without needing a full definition in the header.

## Integration Points
`cache_segment.c` persists `struct pcache_segment_info` and links cache segments. `segment.c` implements the declared bio-copy and init functions. Cache allocation and key-position logic can use `struct pcache_segment_pos` to represent locations inside segment data areas.

## Risks
`segment_pos_advance()` uses `BUG_ON()` for overflow/out-of-bounds, so invalid caller math becomes a kernel crash rather than a recoverable error. Type and has-next bits share the same flags field; new flags must avoid `GENMASK(4, 1)`. The header assumes metadata structures remain tightly coupled to persistent on-media format.

## Test/Build Signals
Build coverage validates type definitions and inline helpers. Runtime signals include successful segment-chain recovery, correct cache-data type encoding in persisted segment info, and no bounds faults during cache key/data allocation.
