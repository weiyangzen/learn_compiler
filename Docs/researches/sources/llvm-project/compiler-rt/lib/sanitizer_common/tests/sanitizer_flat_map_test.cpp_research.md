# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_flat_map_test.cpp

## Purpose
This test validates the sanitizer `TwoLevelMap` flat mapping abstraction for byte-like and large value types, including concurrent shard access.

## Important APIs/Data Structures
It uses `TwoLevelMap<TypeParam, kSize1, kSize2>`, `LocalAddressSpaceView`, and a large `TestStruct` value type. The exercised API includes `Init`, `operator[]`, `contains`, `size`, and `TestOnlyUnmap`.

## Control Flow
A typed test initializes a two-level map, writes sparse entries, checks zero/default values for untouched slots, verifies containment boundaries, and unmaps. A threaded test partitions the map by shard and has four pthread-style workers write/read disjoint indices.

## Dependencies
It depends on `sanitizer_flat_map.h`, GoogleTest, and `sanitizer_pthread_wrappers.h` for portable thread creation.

## Integration Points
Two-level maps are used when sanitizers need sparse address-indexed metadata without eagerly mapping the full logical range. The threaded test checks the expected independent-shard initialization behavior.

## Risks
The test assumes disjoint per-index writes avoid synchronization hazards. It mainly catches lazy mapping and value construction regressions, not arbitrary concurrent write conflicts.

## Test/Build Signals
Passing indicates lazy page-backed map allocation, default initialization, address-space-view access, and basic multi-threaded shard use remain valid.
