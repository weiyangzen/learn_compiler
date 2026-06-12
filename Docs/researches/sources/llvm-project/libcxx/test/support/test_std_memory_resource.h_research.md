# Research: sources/llvm-project/libcxx/test/support/test_std_memory_resource.h

## Purpose
Defines controllable std::pmr::memory_resource implementations and providers used to test polymorphic allocator behavior.

## Important APIs/Data Structures
TestResourceImp<ProviderT,N>, NullProvider, NewDeleteProvider, BufferProvider, NullResource, NewDeleteResource, TestResource/TestResource1/TestResource2, resource_alive/constructed/destructed counters.

## Control Flow
Allocations route through do_allocate, optionally throw via AllocController, delegate storage to a provider, then count allocation metadata. Deallocation records and forwards to the provider. Equality dynamic_casts to matching TestResourceImp and compares value.

## Dependencies
Depends on <memory_resource>, <memory>, <cstdlib>, <cstring>, controlled_allocators.h, uses_alloc_types.h, and test_macros.h.

## Integration Points
Integrated into pmr container and allocator tests that need deterministic allocation counts, simulated failures, buffer-backed storage, or distinct equal/non-equal resources.

## Risks
Risks include alignment and buffer-space accounting, exception-disabled behavior asserting instead of throwing, static lifetime counters requiring reset discipline, and RTTI use in do_is_equal.

## Test/Build Signals
Signals include runtime allocation/deallocation count checks, bad_alloc/runtime_error paths, and compile/link support for std::pmr in the selected standard library.
