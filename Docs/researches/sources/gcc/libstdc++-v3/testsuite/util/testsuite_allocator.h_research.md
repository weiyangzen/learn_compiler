# Research: sources/gcc/libstdc++-v3/testsuite/util/testsuite_allocator.h

## Purpose
Provides the libstdc++ testsuite’s allocator laboratory: tracking allocators, unequal/propagating allocators, minimal standard-conforming allocators, fancy-pointer allocators, nullable pointer helpers, PMR test resources, and allocator-specific validation helpers.

## Important APIs/Data Structures
- Core tracking: `tracker_allocator_counter`, `tracker_allocator<T, Alloc>`, and helpers such as `max_size`.
- Validation helpers: `check_deallocate_null`, `check_allocate_max_size`, and consistency traits for allocator `value_type`.
- Behavior-model allocators: `uneq_allocator`, `propagating_allocator`, `SimpleAllocator`, `default_init_allocator`, `ExplicitConsAlloc`, and `CustomPointerAlloc`.
- Pointer utilities: `NullablePointer`, `PointerBase`, and `PointerBase_void`.
- PMR utilities: `memory_resource` with tracked allocations and `default_resource_mgr`.

## Control Flow
- `tracker_allocator` forwards to an underlying allocator while updating static counters for allocation, deallocation, construction, and destruction.
- `uneq_allocator` records allocation personalities in a global map and verifies that deallocation happens with an equal allocator personality.
- `propagating_allocator` models allocator propagation behavior on copy/move assignment and swap by toggling standard propagation traits.
- `memory_resource` tracks active and freed allocations, validates deallocation size/alignment/address, and can forcibly deallocate all tracked memory.

## Dependencies
- Low-level libstdc++ allocator and pointer support headers.
- `testsuite_hooks.h` for `VERIFY`.
- `unordered_map`/`tr1::unordered_map`, PMR headers, aligned new support, and standard allocator traits depending on language mode.

## Integration Points
- This header is foundational infrastructure for many allocator-focused tests across libstdc++.
- It interacts with `testsuite_allocator.cc` for shared counter storage.
- The variety of allocator models allows tests to probe propagation, equality, pointer abstraction, exception behavior, and PMR semantics without bespoke per-test scaffolding.

## Risks
- The header is large and conditionally compiled across many language modes, making it sensitive to standard-version differences.
- Several types depend on global/shared mutable state (`tracker_allocator_counter`, `uneq_allocator_base::get_map()`), so test isolation matters.
- Many helpers are designed to detect standards conformance edge cases; misuse outside tests could produce surprising verification failures.

## Test/Build Signals
- Compile-time signals are extensive because the header exercises allocator-traits, rebinding, fancy pointers, PMR, and propagation traits.
- Runtime signals include `VERIFY` failures, explicit boolean checks, and exceptions from PMR validation helpers.
- The header is intentionally broad to maximize testsuite coverage of allocator-related requirements.
