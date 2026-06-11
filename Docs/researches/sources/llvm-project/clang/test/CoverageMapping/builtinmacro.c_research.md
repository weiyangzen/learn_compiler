# Research: sources/llvm-project/clang/test/CoverageMapping/builtinmacro.c

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/builtinmacro.c`
- Purpose: Tests coverage mapping of built-in macros, especially `__FILE__`.
- Important symbols/config: `filename()` stores `__FILE__`; `main()` passes concatenated `__FILE__ "test.c"`.
- Dependencies/integration/risk: Tooling-visible source spelling matters; risk is macro expansion interfering with mapping spans.
