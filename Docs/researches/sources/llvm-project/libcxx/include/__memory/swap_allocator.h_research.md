# Research: sources/llvm-project/libcxx/include/__memory/swap_allocator.h

## Purpose

Provides the internal `std::__swap_allocator` helper used by containers to conditionally swap allocator state according to `allocator_traits<Alloc>::propagate_on_container_swap`.

## Important APIs/data structures

The file defines overloads of `__swap_allocator(Alloc&, Alloc&, true_type)`, `__swap_allocator(Alloc&, Alloc&, false_type)`, and the dispatching `__swap_allocator(Alloc&, Alloc&)`. The true branch calls unqualified `swap`; the false branch intentionally does nothing.

## Control flow

The public internal wrapper computes an `integral_constant` from the allocator trait and dispatches. When propagation is enabled, allocator objects are swapped with ADL support. When disabled, container element storage may be swapped by the caller, but allocator members remain bound to their original containers.

## Dependencies

Depends on `allocator_traits`, `integral_constant`, `is_swappable`, and `std::swap`. It also uses libc++ ABI and constexpr/noexcept feature macros to keep behavior consistent across language modes.

## Integration points

Used by allocator-aware containers during `swap` implementations. It centralizes the standard allocator propagation rule so vector, string, deque, and related components do not need to duplicate the trait dispatch.

## Risks

Changing the dispatch can violate allocator propagation requirements or container `swap` noexcept specifications. Calling `swap` when propagation is false would incorrectly exchange allocator ownership; failing to call ADL swap when true would break stateful custom allocators.

## Test/build signals

Build signals include allocator-aware container tests in C++11 and later, especially custom allocators with true and false `propagate_on_container_swap`. Behavioral signals are correct allocator state after container swaps and expected noexcept results.
