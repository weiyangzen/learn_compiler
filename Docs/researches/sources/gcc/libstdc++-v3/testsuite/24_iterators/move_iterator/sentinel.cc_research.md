# Research: sources/gcc/libstdc++-v3/testsuite/24_iterators/move_iterator/sentinel.cc

## Purpose
This libstdc++ testsuite file targets `move_iterator` and exercises its move_iterator adapter behavior.

## Important APIs/Data Structures
The most visible APIs and data structures are `move_sentinel`, `move_iterator`, `is_default_constructible_v`, `is_copy_constructible_v`, `is_copy_assignable_v`, `is_constructible_v`, and 5 more named symbols. Locally defined entry points are `test01`, `test02`, `main`. Helper types include `sentinel`, `iterator`, usually small sentinels, wrappers, or probe classes used to force a particular iterator category or ADL path. Named aliases like `S=std::move_sentinel<const int*>`, `M=std::move_iterator<int*>`, `iterator_category=std::input_iterator_tag`, `value_type=int`, `difference_type=std::ptrdiff_t`, `reference=const int&` show which exact iterator or sentinel specialization the test treats as canonical.

## Control Flow
The main control flow is compile-time: 11 `static_assert` checks drive acceptance and reject category, conversion, or noexcept mismatches before codegen.

## Dependencies
Direct dependencies are the headers `<iterator>`, `<testsuite_hooks.h>`. `<testsuite_hooks.h>` provides the `VERIFY` macro that turns semantic mismatches into test failures.

## Integration Points
The file integrates into the `libstdc++-v3/testsuite/24_iterators` subtree as one narrow probe for `move_iterator`. Because these tests live in the canonical GCC testsuite, they are wired into the regression matrix that catches ABI-neutral semantic changes in iterator wrappers, sentinels, and concepts.

## Risks
These checks are sensitive to trait and concept refactors; a small change in iterator associated types, common-reference rules, or comparison categories can flip many assertions at once.

## Test/Build Signals
DejaGNU marks this as a `run { target c++20 }` test with target filters `c++20` and 1 directive line(s) controlling expectations. The strongest local signals are 11 compile-time assertion(s), 5 runtime `VERIFY` check(s). Successful build coverage therefore depends more on compiler mode and iterator trait behavior than on standalone executable complexity.
