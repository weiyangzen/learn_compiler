# Research: sources/gcc/libstdc++-v3/include/debug/safe_container.h

## Purpose
This header provides an allocator-aware mixin that adapts the lower-level safe-sequence machinery to actual container move and swap semantics. Its job is not to track iterators directly, but to decide when iterator ownership can be transferred versus when all iterators must be invalidated because allocator rules prevent storage transfer.

## Important APIs/Data Structures
The key template is `__gnu_debug::_Safe_container<_SafeContainer, _Alloc, _SafeBase, _IsCxx11AllocatorAware>`. It inherits from `_SafeBase<_SafeContainer>`, which is usually `_Safe_sequence` or `_Safe_node_sequence`. Notable helpers are `_M_cont()` for CRTP access to the derived container, `_M_swap_base()` for delegating iterator-list ownership swaps to the base, the allocator-dispatching move constructor overloads, move assignment, and `_M_swap`.

## Control Flow
On move construction with an allocator, the template chooses behavior based on `std::allocator_traits<_Alloc>::is_always_equal` and, in move assignment or swap, on the allocator propagation traits from `__gnu_cxx::__alloc_traits`. If storage can be transferred safely, `_M_swap_base(__x)` moves iterator ownership so existing safe iterators continue to refer to the logically moved container. If allocators are incompatible and propagation is not allowed, the code invalidates iterators instead of pretending stability. Self-move assignment is handled specially by invalidating all iterators to match the standard’s “valid but unspecified” postcondition.

## Dependencies
The direct include is `ext/alloc_traits.h`, which supplies allocator propagation queries and equality helpers. It also relies on the base safe-sequence type to implement `_M_swap` and `_M_invalidate_all`.

## Integration Points
This mixin sits between concrete debug containers such as `debug/map.h` or `debug/set.h` and the underlying sequence tracking in `safe_sequence.h`. It is the main bridge where standard allocator semantics affect debug iterator behavior. Ordered debug containers instantiate it with `_Safe_node_sequence`, while other containers in libstdc++ can reuse it with a different safe base.

## Risks
Allocator-aware moves are subtle. If the invalidation versus transfer decision is wrong, iterators can remain apparently valid while pointing into moved-from storage, or be invalidated more aggressively than necessary. The CRTP design also assumes the derived container exposes `_M_base()` and `get_allocator()` consistently with standard container semantics.

## Test/Build Signals
The file is almost entirely gated around C++11-and-later allocator traits and move support. Visible checks such as `__glibcxx_check_equal_allocs` signal that swap correctness is validated in debug mode. Useful tests would cover self-move, equal and unequal allocators, propagate-on-move-assign true/false, and swap on allocator-aware containers.
