# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct.cpp

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct.cpp`
Purpose: broad semantic test for canonical loop-form requirements of combined `parallel/serial/kernels loop`, with and without `seq`. Important symbols/config: custom iterator/range types, templates `SeqLoopRules` and `LoopRules`, many malformed `for`/range-for forms, random-access iterator acceptance, and instantiation in `inst()`. Dependencies/integration: drives canonical-loop analysis, loop-variable type classification, terminating-condition checks, monotonic update checks, and range-for acceptance rules. Risks/study notes: foundational file for combined-loop lowering prerequisites; many later clause tests assume these canonical-form checks already pass.
