# Research: sources/llvm-project/libcxx/test/support/iterator_traits_cpp17_iterators.h

## Purpose
Provides intentionally minimal iterator-like types for testing `std::iterator_traits` recognition under Cpp17 iterator rules.

## Important APIs/Data Structures
The file defines unnamed-state structs for legacy iterator, proxy iterator, input iterator, proxy input iterator, forward iterator, bidirectional iterator, and random access iterator shapes. They expose selected typedefs, dereference, increment, equality, decrement, subscript, ordering, and arithmetic operations.

## Control Flow
There is no runtime state or implementation body; the declarations exist so type traits and concepts can inspect expression validity and nested type availability.

## Dependencies
The header is self-contained and intentionally avoids standard-library includes, relying on declarations only.

## Integration Points
Iterator-traits tests include this file to probe legacy category deduction, especially when postfix increment returns a different type or dereference returns a proxy value.

## Risks
Because members are only declared, these types should be used for compile-time inspection, not runtime execution. Adding definitions could accidentally make invalid runtime tests link.

## Test/Build Signals
Compilation of tests using these declarations is the primary signal; failures usually indicate changed iterator-traits detection behavior.
