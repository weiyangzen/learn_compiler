# Research: sources/llvm-project/clang/test/Parser/cxx2b-lambdas-ext-warns.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx2b-lambdas-ext-warns.cpp`
- Purpose: extension/compatibility warnings for new C++23 lambda forms (`[] constexpr`, `static`, declaration attributes after introducer).
- Key items: `L1`..`L3`, namespace `GH161070` with `__arm_streaming` and `[[assume(true)]]` after `[]`.
- Role / risks / notes: complements the main lambda parser suite by focusing on warning policy across standards and target-specific attributes.
