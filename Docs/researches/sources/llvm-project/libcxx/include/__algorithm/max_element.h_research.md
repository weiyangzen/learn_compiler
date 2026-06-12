# Research: sources/llvm-project/libcxx/include/__algorithm/max_element.h

## Purpose

`max_element.h` implements `std::max_element` over forward iterators.

## Important APIs/Data Structures

`__max_element` scans with `__comp_ref_type`; public overloads validate comparator callability and default to `__less<>`. Visible declarations/signals in this header include `_Compare`, `_ForwardIterator`, `__max_element`, `__comp`, `max_element`.

## Control Flow

Starting at the first element, it advances and replaces the saved iterator whenever the current saved value compares less than the new value.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/comp.h`, `__algorithm/comp_ref_type.h` and support headers `__config`, `__iterator/iterator_traits.h`, `__type_traits/is_callable.h`.

## Integration Points

It is used by `max` initializer-list overloads and as the classic maximum-location algorithm.

## Risks

Tie handling keeps the first maximum; invalid comparators or input iterators weaker than forward can break expectations.

## Test/Build Signals

Tests should cover empty ranges, ties, custom comparators, first/last maximum, and constexpr execution.
