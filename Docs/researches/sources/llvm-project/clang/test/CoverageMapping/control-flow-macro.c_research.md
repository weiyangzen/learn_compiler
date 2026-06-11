# Research: sources/llvm-project/clang/test/CoverageMapping/control-flow-macro.c

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/control-flow-macro.c`
- Purpose: Verifies control-flow keywords introduced by macros still get correct coverage regions.
- Important symbols/config: `#define ifc if`; `main` uses `ifc(1) return 0;` twice.
- Dependencies/integration/risk: Macro-expanded statement keywords are a fragile source-location case.
