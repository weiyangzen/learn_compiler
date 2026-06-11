# Research: sources/llvm-project/clang/test/Modules/Inputs/builtin.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/builtin.h`
Defines global `i`, pointer `p`, and uses constant-string builtins `__builtin___CFStringMakeConstantString` / `__builtin___NSStringMakeConstantString`. Role is builtin function/module import fixture. Risk/study: global definitions plus builtin calls are intentional.
