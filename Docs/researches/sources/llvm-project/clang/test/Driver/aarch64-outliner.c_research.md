# Research: sources/llvm-project/clang/test/Driver/aarch64-outliner.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-outliner.c`
Purpose: verifies `-moutline` and `-mno-outline` translate to the expected LLVM backend flags controlling the machine outliner. Important outputs are `-mllvm -enable-machine-outliner` and `-enable-machine-outliner=never`. Risk/study: backend pass control at driver layer.
