# Research: sources/gcc/libstdc++-v3/testsuite/24_iterators/move_iterator/move_only.cc

## Purpose
This libstdc++ testsuite file targets `move_iterator` and exercises its move_iterator adapter behavior. Source comments identify the focus as: LWG 3391 made the const& overload of move_iterator::base().

## Important APIs/Data Structures
The most visible APIs and data structures are `iterator_traits`, `ptrdiff_t`, `input_iterator_tag`, `input_iterator`, `forward`, `move_iterator`, and 2 more named symbols. Locally defined entry points are `test01`. Helper types include `move_only_iterator`, `std`, usually small sentinels, wrappers, or probe classes used to force a particular iterator category or ADL path. Named aliases like `value_type=int`, `difference_type=std::ptrdiff_t`, `iterator_category=std::input_iterator_tag`, `move_only_move_iterator=std::move_iterator<move_only_iterator>` show which exact iterator or sentinel specialization the test treats as canonical.

## Control Flow
The main control flow is compile-time: 5 `static_assert` checks drive acceptance and reject category, conversion, or noexcept mismatches before codegen.

## Dependencies
Direct dependencies are the headers `<iterator>`.

## Integration Points
The file integrates into the `libstdc++-v3/testsuite/24_iterators` subtree as one narrow probe for `move_iterator`. Because these tests live in the canonical GCC testsuite, they are wired into the regression matrix that catches ABI-neutral semantic changes in iterator wrappers, sentinels, and concepts.

## Risks
These checks are sensitive to trait and concept refactors; a small change in iterator associated types, common-reference rules, or comparison categories can flip many assertions at once.

## Test/Build Signals
DejaGNU marks this as a `compile { target c++20 }` test with target filters `c++20` and 1 directive line(s) controlling expectations. The strongest local signals are 5 compile-time assertion(s). Successful build coverage therefore depends more on compiler mode and iterator trait behavior than on standalone executable complexity.
