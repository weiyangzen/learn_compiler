# Research: sources/gcc/libstdc++-v3/testsuite/24_iterators/contiguous/tag.cc

## Purpose
This libstdc++ testsuite file targets `contiguous` and exercises its iterator tag/category relationship.

## Important APIs/Data Structures
The most visible APIs and data structures are `contiguous_iterator_tag`, `random_access_iterator_tag`, `iterator_traits`, `is_empty_v`, `is_trivially_copy_constructible_v`, `is_base_of_v`, and 2 more named symbols.

## Control Flow
The main control flow is compile-time: 6 `static_assert` checks drive acceptance and reject category, conversion, or noexcept mismatches before codegen.

## Dependencies
Direct dependencies are the headers `<iterator>`.

## Integration Points
The file integrates into the `libstdc++-v3/testsuite/24_iterators` subtree as one narrow probe for `contiguous`. Because these tests live in the canonical GCC testsuite, they are wired into the regression matrix that catches ABI-neutral semantic changes in iterator wrappers, sentinels, and concepts.

## Risks
These checks are sensitive to trait and concept refactors; a small change in iterator associated types, common-reference rules, or comparison categories can flip many assertions at once.

## Test/Build Signals
DejaGNU marks this as a `compile { target c++20 }` test with target filters `c++20` and 1 directive line(s) controlling expectations. The strongest local signals are 6 compile-time assertion(s). Successful build coverage therefore depends more on compiler mode and iterator trait behavior than on standalone executable complexity.
