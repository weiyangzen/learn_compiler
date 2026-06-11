# Research: sources/llvm-project/clang/test/CodeGen/builtin-recursive.cpp

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-recursive.cpp`
Minimal regression for a historical crash/read-past-end involving builtin handling triggered by including `stdio.h` and calling `vprintf(0, 0)`. There is no FileCheck because the purpose is compile stability, so study this as a parser/Sema robustness test rather than IR-shape validation.
