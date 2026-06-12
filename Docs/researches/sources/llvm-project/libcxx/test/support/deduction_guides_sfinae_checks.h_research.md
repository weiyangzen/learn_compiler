# Research: sources/llvm-project/libcxx/test/support/deduction_guides_sfinae_checks.h

## Purpose
Provides reusable compile-time checks that class template argument deduction guides for containers SFINAE away for invalid iterator, allocator, comparator, hash, predicate, and range arguments.

## Important APIs/data structures
`SFINAEs_away<Instantiated, CtrArgs...>` detects whether `Instantiated(std::declval<CtrArgs>()...)` is ill-formed. `Empty` serves as a bad allocator placeholder. C++23 sections define `RangeT` and `BadRangeT`. Four main functions group expectations: `SequenceContainerDeductionGuidesSfinaeAway`, `ContainerAdaptorDeductionGuidesSfinaeAway`, `AssociativeContainerDeductionGuidesSfinaeAway`, and `UnorderedContainerDeductionGuidesSfinaeAway`.

## Control flow
Each helper derives the relevant value, allocator, iterator, initializer-list, comparator, hash, and range types from an instantiated container and emits `static_assert` or `LIBCPP_STATIC_ASSERT` checks for invalid constructor shapes.

## Dependencies
Uses standard type traits, memory, iterator, initializer-list, vector, functional, and `test_macros.h`. C++23 range checks include `almost_satisfies_types.h`.

## Integration points
Included by CTAD tests for sequence containers, container adaptors, associative containers, and unordered containers to avoid restating large invalid-overload matrices.

## Risks
Some checks are libc++-specific through `LIBCPP_STATIC_ASSERT` and output-iterator choices. Comments document standard ambiguities where bad allocators may be interpreted as comparators or hashers instead of SFINAEing away.

## Test/build signals
The file is compile-time only. Any regression in deduction-guide constraints produces a static assertion failure or unexpected successful instantiation.
