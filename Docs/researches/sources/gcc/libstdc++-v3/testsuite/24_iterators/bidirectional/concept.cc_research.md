# Research: sources/gcc/libstdc++-v3/testsuite/24_iterators/bidirectional/concept.cc

## Purpose
This libstdc++ testsuite file targets `bidirectional` and exercises its concept conformance matrix.

## Important APIs/Data Structures
The most visible APIs and data structures are `bidirectional_iterator`, `array`, `deque`, `forward_list`, `list`, `string`, and 3 more named symbols. Helper types include `A`, `B`, usually small sentinels, wrappers, or probe classes used to force a particular iterator category or ADL path.

## Control Flow
The main control flow is compile-time: 27 `static_assert` checks drive acceptance and reject category, conversion, or noexcept mismatches before codegen.

## Dependencies
Direct dependencies are the headers `<iterator>`, `<array>`, `<deque>`, `<forward_list>`, `<list>`, `<string>`, `<string_view>`, `<vector>`.

## Integration Points
The file integrates into the `libstdc++-v3/testsuite/24_iterators` subtree as one narrow probe for `bidirectional`. Because these tests live in the canonical GCC testsuite, they are wired into the regression matrix that catches ABI-neutral semantic changes in iterator wrappers, sentinels, and concepts.

## Risks
These checks are sensitive to trait and concept refactors; a small change in iterator associated types, common-reference rules, or comparison categories can flip many assertions at once.

## Test/Build Signals
DejaGNU marks this as a `compile { target c++20 }` test with target filters `c++20` and 1 directive line(s) controlling expectations. The strongest local signals are 27 compile-time assertion(s). Successful build coverage therefore depends more on compiler mode and iterator trait behavior than on standalone executable complexity.
