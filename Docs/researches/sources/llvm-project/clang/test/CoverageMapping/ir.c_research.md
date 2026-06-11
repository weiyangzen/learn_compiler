# Research: sources/llvm-project/clang/test/CoverageMapping/ir.c

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/ir.c`
- Purpose: Checks raw LLVM IR structures used for coverage mapping records and `llvm.used` retention.
- Important symbols/config: `foo`, `main`, unused inline function; target-specific section names for Darwin and Windows; `@__covrec_*`, `@__llvm_coverage_mapping`.
- Dependencies/integration/risk: Binary-tooling relevant: section names, comdat, and retention affect linker/runtime integration.
