# Research: sources/llvm-project/clang/test/Driver/arm-machine-outliner.c

Source group: `group-005805-ac50b339b52f`
Grouped report: `Docs/researches/groups/group-005805-ac50b339b52f_research.md`

## `sources/llvm-project/clang/test/Driver/arm-machine-outliner.c`
Purpose: checks that `-moutline` and `-mno-outline` become either direct `-mllvm -enable-machine-outliner...` flags or LTO plugin options under `-flto`. Integration role: links frontend flag parsing to backend/LTO plumbing.
