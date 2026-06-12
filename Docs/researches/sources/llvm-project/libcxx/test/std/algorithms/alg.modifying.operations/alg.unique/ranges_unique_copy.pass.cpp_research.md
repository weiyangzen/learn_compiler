# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.unique/ranges_unique_copy.pass.cpp

## Purpose
This large C++20 ranges test verifies `std::ranges::unique_copy` for iterator/sentinel and range overloads, especially the three specification branches for remembering the last unique value depending on input/output iterator capabilities.

## Important APIs/Data Structures
The APIs are `std::ranges::unique_copy(first,last,out,comp,proj)` and `std::ranges::unique_copy(range,out,comp,proj)`, returning `std::ranges::unique_copy_result`. Local concepts validate input range, output, copyability, comparator, and the forward/input/storable disjunction. Custom types `AssignableFromMoveOnly`, `CopyAssignableNotCopyConstructible`, and `InputAndOutputIterator` model tricky copy paths.

## Control Flow
Generic helpers run duplicate-shape cases across input/output iterator and sentinel matrices. `test()` then exercises the forward-input reread path with `MoveOnly`, the output-reread path with non-copy-constructible values, the temporary-copy path for input/output iterators, custom comparator/projection behavior, and predicate/projection call complexity.

## Dependencies
It uses `<algorithm>`, `<array>`, `<concepts>`, `<functional>`, `<ranges>`, and helper headers `almost_satisfies_types.h`, `counting_predicates.h`, `counting_projection.h`, `MoveOnly.h`, and `test_iterators.h`.

## Integration Points
This file is central to ranges `unique_copy` conformance because it maps standard wording constraints directly to compile-time `static_assert` coverage.

## Risks
The coverage is broad but still synthetic; real proxy-output iterators outside libc++ helpers may expose additional issues.

## Test/Build Signals
Standards before C++20 are unsupported. Runtime and `static_assert(test())` execution validate constexpr conformance.
