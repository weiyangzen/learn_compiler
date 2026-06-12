# Research: sources/gcc/libstdc++-v3/testsuite/24_iterators/customization_points/iter_swap.cc

## Purpose
This libstdc++ testsuite file targets `customization_points` and exercises its ranges customization point dispatch.

## Important APIs/Data Structures
The most visible APIs and data structures are `ranges`, `iter_swap`, `is_customization_point_object`. Locally defined entry points are `X`, `test_X`, `test01`, `main`. Helper types include `X`, usually small sentinels, wrappers, or probe classes used to force a particular iterator category or ADL path.

## Control Flow
The main control flow is compile-time: 2 `static_assert` checks drive acceptance and reject category, conversion, or noexcept mismatches before codegen.

## Dependencies
Direct dependencies are the headers `<iterator>`, `<testsuite_hooks.h>`, `<testsuite_iterators.h>`. `<testsuite_hooks.h>` provides the `VERIFY` macro that turns semantic mismatches into test failures. `<testsuite_iterators.h>` supplies synthetic iterator and range wrappers so the test can isolate category-specific behavior without depending on container internals.

## Integration Points
The file integrates into the `libstdc++-v3/testsuite/24_iterators` subtree as one narrow probe for `customization_points`. Because these tests live in the canonical GCC testsuite, they are wired into the regression matrix that catches ABI-neutral semantic changes in iterator wrappers, sentinels, and concepts.

## Risks
These checks are sensitive to trait and concept refactors; a small change in iterator associated types, common-reference rules, or comparison categories can flip many assertions at once.

## Test/Build Signals
DejaGNU marks this as a `run { target c++20 }` test with target filters `c++20` and 1 directive line(s) controlling expectations. The strongest local signals are 2 compile-time assertion(s), 1 runtime `VERIFY` check(s). Successful build coverage therefore depends more on compiler mode and iterator trait behavior than on standalone executable complexity.
