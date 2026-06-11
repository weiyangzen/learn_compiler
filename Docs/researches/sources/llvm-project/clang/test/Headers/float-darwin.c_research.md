# Research: sources/llvm-project/clang/test/Headers/float-darwin.c

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/float-darwin.c`
- Purpose: Darwin `float.h` include-next regression under a fake sysroot.
- Notes: It validates both SDK-provided additions like `FLT_HAS_SUBNORM` and builtin-provided macros like `FLT_MAX`; useful for header layering study.
