# Research: sources/llvm-project/clang/test/Analysis/symbolcast-floatingpoint.cpp

Source group: `group-005048-01612712b5eb`
Grouped report: `Docs/researches/groups/group-005048-01612712b5eb_research.md`

## `sources/llvm-project/clang/test/Analysis/symbolcast-floatingpoint.cpp`
Purpose: verifies symbolic floating-point casts are not redundantly layered when storing then loading a casted expression. `double D = n / 30; clang_analyzer_dump(D);` must show one `(double)` cast around the integer division, not nested duplicate casts. Integration role: targets `RegionStore`/symbol-cast interaction rather than arithmetic correctness. The run matrix toggles `support-symbolic-integer-casts`, but expected output is identical.
