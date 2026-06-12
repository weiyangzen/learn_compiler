# Research: sources/llvm-project/lldb/source/Target/MemoryTagMap.cpp

## Purpose
Stores memory tags by granule address and retrieves expanded tag ranges for memory-tagging architectures.

## Important APIs/data structures
`MemoryTagMap` owns a pointer to a `MemoryTagManager` and an address-to-tag map. Tags are returned as `std::vector<std::optional<addr_t>>`, preserving missing granules when at least one tag exists.

## Control flow
Construction asserts a valid manager. `InsertTags` assumes the starting address is untagged and granule-aligned, then stores consecutive tags by granule size. `GetTags` strips tag bits, expands the request to granule boundaries, gathers optional tags for each granule, and returns an empty vector if no tags were found at all.

## Dependencies
Depends on `MemoryTagManager` for granule size, tag-bit removal, and granule-range expansion.

## Integration points
Used by memory-tag read paths to cache or represent tags associated with target memory ranges.

## Risks
Insert-side alignment and tag-bit assumptions are not checked beyond comments/assertions. Empty-vector means "no known tags", while a non-empty vector can still contain missing granules.

## Test/build signals
Signals include memory-tag map tests for unaligned requests, partial tag coverage, tag-bit stripping, and granule expansion.
