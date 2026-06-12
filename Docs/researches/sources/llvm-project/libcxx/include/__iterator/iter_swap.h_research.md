# Research: sources/llvm-project/libcxx/include/__iterator/iter_swap.h

## Purpose
Defines C++20 `std::ranges::iter_swap`, the customization point for swapping referents of iterators.

## Important APIs/Data Structures
CPO object `ranges::iter_swap` dispatches through ADL `iter_swap`, then direct `ranges::swap(*a,*b)` for swappable references, then move-mediated exchange for indirectly movable/storable iterators.

## Control Flow
The CPO checks dispatch viability in priority order and applies the first valid strategy, with noexcept calculated from the selected operation.

## Dependencies
Uses iter_move, readable traits, swappable concepts, indirectly movable/storable constraints, type traits, and move/forward helpers. Observed includes in this header: `__concepts/class_or_enum.h`, `__concepts/swappable.h`, `__config`, `__iterator/concepts.h`, `__iterator/iter_move.h`, `__iterator/iterator_traits.h`, `__iterator/readable_traits.h`, `__type_traits/remove_cvref.h`, `__utility/declval.h`, `__utility/forward.h`, `__utility/move.h`, `__undef_macros`. Feature/availability gates observed: C++20.

## Integration Points
Core customization used by sorting, permutation, and iterator adaptors to support proxy references and specialized swap behavior.

## Risks
Dispatch priority is critical; choosing generic swap before ADL can break custom iterators. Move-mediated fallback must avoid double moves or invalid proxy writes.

## Test/Build Signals
Cover ADL iter_swap, normal references, proxy references, move-only values, noexcept propagation, ill-formed constraints, and algorithms relying on iter_swap.
