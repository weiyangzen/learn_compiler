# Research: sources/llvm-project/libcxx/include/__iterator/iterator_with_data.h

## Purpose
Defines an internal C++20 iterator adaptor that carries auxiliary data alongside a forward iterator.

## Important APIs/Data Structures
Type `__iterator_with_data<Iterator, Data>` exposes iterator typedefs, construction from iterator/data, `__get_iter`, rvalue `__get_data`, increment/decrement when supported, dereference, equality, `iter_move`, and `iter_swap`.

## Control Flow
The adaptor forwards movement and dereference to the stored iterator while retaining an associated data payload. `__get_data` moves the payload out when the adaptor is consumed.

## Dependencies
Uses iterator concepts, traits, iter_move/iter_swap, comparison helpers, and move support. Observed includes in this header: `__compare/compare_three_way_result.h`, `__compare/three_way_comparable.h`, `__config`, `__iterator/concepts.h`, `__iterator/incrementable_traits.h`, `__iterator/iter_move.h`, `__iterator/iter_swap.h`, `__iterator/iterator_traits.h`, `__iterator/readable_traits.h`, `__utility/move.h`, `__undef_macros`. Feature/availability gates observed: C++20.

## Integration Points
Used by libc++ ranges/view internals that need to return an iterator plus cached state or metadata without defining a bespoke iterator every time.

## Risks
The `iter_swap` implementation is delicate because it must swap underlying iterator referents, not payload accidentally. Data movement through `__get_data` leaves the wrapper consumed.

## Test/Build Signals
Cover forward and bidirectional bases, equality, payload extraction, iter_move, iter_swap, concept/category reporting, and move-only data.
