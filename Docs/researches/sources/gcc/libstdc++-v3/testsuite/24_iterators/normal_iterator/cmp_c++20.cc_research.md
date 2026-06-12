# Research: sources/gcc/libstdc++-v3/testsuite/24_iterators/normal_iterator/cmp_c++20.cc

## Purpose
This libstdc++ testsuite file targets `normal_iterator` and exercises its normal_iterator wrapper behavior. Source comments identify the focus as: User-defined pointer type that supports operator< but not operator<=>.

## Important APIs/Data Structures
The most visible APIs and data structures are `vector`, `totally_ordered`, `three_way_comparable`, `compare_three_way_result_t`, `same_as`, `strong_ordering`, and 7 more named symbols. Locally defined entry points are `test01`, `Alloc`, `allocate`, `deallocate`, `test02`, `test03`. Helper types include `Pointer`, `Alloc`, `P`, `C`, usually small sentinels, wrappers, or probe classes used to force a particular iterator category or ADL path. Named aliases like `V=std::vector<int>`, `C=std::compare_three_way_result_t<V::iterator>`, `V=std::vector<int, Alloc<int>>`, `pointer=P`, `I=__gnu_cxx::__normal_iterator<P, C>` show which exact iterator or sentinel specialization the test treats as canonical.

## Control Flow
The main control flow is compile-time: 8 `static_assert` checks drive acceptance and reject category, conversion, or noexcept mismatches before codegen.

## Dependencies
Direct dependencies are the headers `<iterator>`, `<vector>`, `<testsuite_allocator.h>`.

## Integration Points
The file integrates into the `libstdc++-v3/testsuite/24_iterators` subtree as one narrow probe for `normal_iterator`. Because these tests live in the canonical GCC testsuite, they are wired into the regression matrix that catches ABI-neutral semantic changes in iterator wrappers, sentinels, and concepts.

## Risks
These checks are sensitive to trait and concept refactors; a small change in iterator associated types, common-reference rules, or comparison categories can flip many assertions at once.

## Test/Build Signals
DejaGNU marks this as a `compile { target c++20 }` test with target filters `c++20` and 1 directive line(s) controlling expectations. The strongest local signals are 8 compile-time assertion(s). Successful build coverage therefore depends more on compiler mode and iterator trait behavior than on standalone executable complexity.
