# Research: sources/llvm-project/clang/test/SemaCXX/operator-arrow-depth.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/operator-arrow-depth.cpp`
Validates `-foperator-arrow-depth=N` recursion limiting for chained `operator->`. Templates `A<N>` / `B<N>` synthesize deep delegation, `good` stays under the limit, `bad` exceeds it and must produce a bounded diagnostic/backtrace. Integration is overload lookup recursion protection; risk is crash/diagnostic-quality regression.
