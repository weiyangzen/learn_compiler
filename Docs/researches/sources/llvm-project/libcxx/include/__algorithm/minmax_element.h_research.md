# Research: sources/llvm-project/libcxx/include/__algorithm/minmax_element.h

## Purpose

`minmax_element.h` implements `std::minmax_element`, returning iterators to the first minimum and last maximum.

## Important APIs/Data Structures

`_MinmaxElementLessFunc` wraps comparator/projection invocation; `__minmax_element_impl` performs the pairwise scan. Visible declarations/signals in this header include `_Comp`, `_Proj`, `_MinmaxElementLessFunc`, `_Iter`, `_Sent`, `_ForwardIterator`, `_Compare`, `__comp_`, `__proj_`, `__invoke`, `__minmax_element_impl`, `__result`, `__less`, `minmax_element`, ....

## Control Flow

After initializing from the first one or two elements, it processes pairs, first ordering each pair, then comparing the smaller to the current min and larger to the current max.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/comp.h` and support headers `__config`, `__functional/identity.h`, `__iterator/iterator_traits.h`, `__type_traits/invoke.h`, `__type_traits/is_callable.h`, `__utility/pair.h`.

## Integration Points

It supports `minmax` initializer-list overloads and ranges minmax-element wrappers.

## Risks

Odd-length handling and tie rules are subtle: minimum keeps the first equivalent, maximum advances to the last equivalent.

## Test/Build Signals

Tests should cover empty/singleton ranges, odd/even counts, duplicates/ties, custom comparators, and projection behavior.
