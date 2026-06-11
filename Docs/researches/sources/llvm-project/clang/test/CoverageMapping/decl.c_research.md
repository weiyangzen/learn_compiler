# Research: sources/llvm-project/clang/test/CoverageMapping/decl.c

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/decl.c`
- Purpose: Ensures declarations without emitted definitions do not get duplicate coverage maps.
- Important symbols/config: `foo` inline plus `extern inline`, `bar` plus `extern`.
- Dependencies/integration/risk: Coverage metadata must track emitted definitions only.
