# Research: sources/llvm-project/libcxx/test/std/containers/unord/unord.map/unord.map.modifiers/merge.pass.cpp

## Purpose
This file is a runtime conformance test for std::unordered_map. It checks node transfer into a unique-key `std::unordered_map` from lvalue and rvalue sources.

## Important APIs/Data Structures
- Primary API under test: C++17 `unordered_map::merge` from unordered maps and unordered multimaps.
- Main container/data structures: std::unordered_map, its `value_type` pairs, iterators, bucket/local-iterator types, allocator/hash/equality state, and any node/range helper types used by the tested overload.
- Test fixtures and helper types come from the local libc++ test support layer when included, especially allocator models, iterator wrappers, transparent lookup types, move-only/counter types, and ADL-hijacking sentinels.

## Control Flow
builds destination/source containers with overlapping and non-overlapping keys, merges across map and multimap sources, and verifies resulting sizes, retained duplicates in the source, and object lifetime with `Counter`.

## Dependencies
The file includes <unordered_map>, <cassert>, "test_macros.h", "Counter.h". libc++ helper dependencies are test_macros.h, Counter.h. Lit directives: UNSUPPORTED: c++03, c++11, c++14.

## Integration Points
This test sits in the libc++ unordered-container conformance suite and exercises std::unordered_map through the public `<unordered_map>` API. It integrates with lit via the filename suffix `merge.pass.cpp` and with shared libc++ helper headers for allocator, iterator, transparent-lookup, comparison, or diagnostic scaffolding as needed.

## Risks
guards node transfer without allocation, duplicate-key rejection, source-container residual state, cross-container hash/predicate compatibility, and lifetime correctness.

## Test/Build Signals
Build/test signal: `runtime conformance test`. Runtime assertions drive the pass condition; approximate assertion macro uses in the file: 19.
