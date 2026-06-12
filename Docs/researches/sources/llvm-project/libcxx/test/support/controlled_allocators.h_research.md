# Research: sources/llvm-project/libcxx/test/support/controlled_allocators.h

## Purpose
Defines instrumented allocators and an allocation controller for tests that need to observe allocation size, alignment, construct/destroy calls, equality checks, and allocator special-member behavior.

## Important APIs/data structures
`AllocController` records copy/move construction, live allocations, allocation and deallocation sizes, alignments, pointers, construct/destroy type IDs, and equality checks. `CountingAllocator<T, ID>` performs real allocations and records all allocator operations. `CountingAllocator<void, ID>` supports void rebinding without construct/destroy. `MinAlignedAllocator<T>` deliberately returns minimally aligned storage. `NullAllocator<T>` records allocation requests but returns `nullptr`. `TestException` is a simple exception marker.

## Control flow
Allocators forward copy and move events to `AllocController`. Allocation records pointer, byte count, and alignment; deallocation reverses live counters. Construct and destroy use placement new and destructors, then record type and argument packs via `type_id.h`.

## Dependencies
Requires C++11. Uses `<memory>`, type traits, C memory utilities, `<new>`, assertions, `test_macros.h`, and `type_id.h`.

## Integration points
Used by allocator-aware library tests, especially containers and smart-pointer utilities, to verify exact allocator behavior and alignment assumptions.

## Risks
`AllocController::reset` uses `memset` on the controller; this works because fields are scalar/pointer types but would be unsafe if non-trivial members were added. `MinAlignedAllocator` is intentionally nonstandard in alignment behavior and should only be used by tests expecting that.

## Test/build signals
Controller `check*` methods provide direct assertions for the latest allocation, deallocation, construction, destruction, and equality call counts.
