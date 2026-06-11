# Research: sources/llvm-project/clang/test/SemaCXX/value-dependent-exprs.cpp

Source group: `group-006080-1283b40a7db3`
Grouped report: `Docs/researches/groups/group-006080-1283b40a7db3_research.md`

## `sources/llvm-project/clang/test/SemaCXX/value-dependent-exprs.cpp`
- Purpose: no-diagnostic acceptance test for value-dependent expressions in declarations and class members.
- Important symbols/config: template `C0<I>` uses `I` in bit-fields, array bounds, enum values, and a static constant.
- Dependencies/integration: value dependence propagation in semantic analysis.
- Risks/study notes: many more exotic cases are intentionally `#if 0`; this file currently protects the accepted baseline only.
