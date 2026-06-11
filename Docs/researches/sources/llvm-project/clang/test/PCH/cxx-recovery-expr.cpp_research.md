# Research: sources/llvm-project/clang/test/PCH/cxx-recovery-expr.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx-recovery-expr.cpp`
Purpose: robustness test for recovery ASTs inside a PCH. Important symbols are `int func(int); int s = func();` where call is ill-formed due to missing argument, but PCH is built with `-frecovery-ast`. Dependencies/integration: error-recovery nodes surviving PCH import and later codegen. Risk/study note: this is deliberately erroneous input.
