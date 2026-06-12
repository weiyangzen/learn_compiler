# Research: sources/llvm-project/libcxx/include/__cxx03/__memory/swap_allocator.h

## Purpose
Provides allocator-swap helpers that respect `allocator_traits` propagation rules.

## Important APIs/Data Structures
`__swap_allocator(Alloc&, Alloc&)` and overloads selected by `propagate_on_container_swap` perform or skip allocator swapping as required.

## Control Flow
The helper inspects `allocator_traits<Alloc>::propagate_on_container_swap`. When true it swaps allocator objects; when false it leaves them untouched, matching container swap requirements.

## Dependencies
Depends on allocator traits, type traits/integral constants, and swap utilities from the libc++ support headers.

## Integration Points
Used by containers during `swap` to centralize allocator propagation behavior and assertions around allocator compatibility.

## Risks
Swapping allocators when propagation is false can invalidate deallocation ownership; not swapping when true breaks stateful allocator semantics. Container code may also need equal-allocator preconditions when propagation is false.

## Test/Build Signals
Build signals are use from vector/string/deque-like swap implementations. Test signals include propagating and non-propagating stateful allocators, unequal allocator assertions where enabled, noexcept behavior, and no accidental swap for stateless defaults.
