# Research: sources/llvm-project/clang/test/Driver/function-alignment.c

Source group: `group-005810-c31c1f5104f5`
Grouped report: `Docs/researches/groups/group-005810-c31c1f5104f5_research.md`

## `sources/llvm-project/clang/test/Driver/function-alignment.c`
Purpose: tests normalization/validation of `-falign-functions[=N]` into LLVM’s `-function-alignment`. Important behavior: default/`=1` omit the flag, `=2` maps to `"1"`, `=3`/`=4` map to `"2"`, and invalid integral inputs diagnose. Study note: this reveals power-of-two style lowering rather than direct passthrough.
