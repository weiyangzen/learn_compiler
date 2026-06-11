# Research: sources/llvm-project/clang/test/CoverageMapping/Inputs/md.def

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/Inputs/md.def`
- Purpose: Small `.def` include file for macro-driven include tests.
- Important symbols/config: `HANDLE_MD(Val1/Val2)`, then `#undef HANDLE_MD`.
- Dependencies/integration/risk: Useful for include/macro source-location coverage, not standalone semantics.
