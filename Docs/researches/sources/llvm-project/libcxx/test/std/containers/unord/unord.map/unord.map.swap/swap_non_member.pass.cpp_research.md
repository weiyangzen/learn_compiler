# Research: sources/llvm-project/libcxx/test/std/containers/unord/unord.map/unord.map.swap/swap_non_member.pass.cpp

## Purpose
This file is a runtime conformance test for std::unordered_map. It checks non-member swap delegates correctly for `std::unordered_map`.

## Important APIs/Data Structures
- Primary API under test: non-member `swap(unordered_map&, unordered_map&)`.
- Main container/data structures: std::unordered_map, its `value_type` pairs, iterators, bucket/local-iterator types, allocator/hash/equality state, and any node/range helper types used by the tested overload.
- Test fixtures and helper types come from the local libc++ test support layer when included, especially allocator models, iterator wrappers, transparent lookup types, move-only/counter types, and ADL-hijacking sentinels.

## Control Flow
builds populated maps with custom hash, equality, and allocator state, swaps them, and verifies contents, size, allocator/hash/predicate state, and iterator traversal; includes allocator variants.

## Dependencies
The file includes <unordered_map>, <string>, <cassert>, <cstddef>, "../../../test_compare.h", "../../../test_hash.h", "test_macros.h", "test_allocator.h", "min_allocator.h". libc++ helper dependencies are ../../../test_compare.h, ../../../test_hash.h, test_macros.h, test_allocator.h, min_allocator.h. It is available wherever the surrounding libc++ test configuration supports the exercised API.

## Integration Points
This test sits in the libc++ unordered-container conformance suite and exercises std::unordered_map through the public `<unordered_map>` API. It integrates with lit via the filename suffix `swap_non_member.pass.cpp` and with shared libc++ helper headers for allocator, iterator, transparent-lookup, comparison, or diagnostic scaffolding as needed.

## Risks
guards integration between ADL/non-member swap and member swap, state exchange, allocator propagation rules, and preservation of unordered-map invariants.

## Test/Build Signals
Build/test signal: `runtime conformance test`. Runtime assertions drive the pass condition; approximate assertion macro uses in the file: 268.
