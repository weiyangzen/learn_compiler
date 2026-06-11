# Research: sources/llvm-project/clang/test/CoverageMapping/include-macros.c

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/include-macros.c`
- Purpose: Verifies nested include-driven macro expansions are represented with the correct expansion stack in coverage mapping.
- Important symbols/config: includes `Inputs/macros.h`, calls `M2("a", "b")`.
- Dependencies/integration/risk: Mostly a source-location provenance test across main file, header, and nested macro bodies.
