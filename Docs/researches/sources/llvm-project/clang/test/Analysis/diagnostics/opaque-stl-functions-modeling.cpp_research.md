# Research: sources/llvm-project/clang/test/Analysis/diagnostics/opaque-stl-functions-modeling.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/diagnostics/opaque-stl-functions-modeling.cpp`
Smoke test for `apiModeling.OpaqueSTLFunctionsModeling`. `std::sort`, `std::stable_sort`, and `std::inplace_merge` should be modeled as opaque-but-safe operations, and the egraph dump must show this checker participating three times.
