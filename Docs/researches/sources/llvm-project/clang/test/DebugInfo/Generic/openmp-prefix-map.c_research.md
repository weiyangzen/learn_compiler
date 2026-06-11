# Research: sources/llvm-project/clang/test/DebugInfo/Generic/openmp-prefix-map.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/openmp-prefix-map.c`
Purpose: verifies `-fdebug-prefix-map` also sanitizes OpenMP-generated debug strings, avoiding leaked original paths in outlined-region descriptors. Important symbols are `foo`, `work1/work2/work12`, and pragmas `parallel`, `parallel for`, `target teams`. Integration spans OpenMP outlining plus debug string generation; risk is hidden path leaks in synthesized metadata.
