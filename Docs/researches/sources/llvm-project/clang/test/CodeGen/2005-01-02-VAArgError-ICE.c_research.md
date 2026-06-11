# Research: sources/llvm-project/clang/test/CodeGen/2005-01-02-VAArgError-ICE.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2005-01-02-VAArgError-ICE.c`
Purpose: erroneous-source regression ensuring bad `va_start` usage does not ICE. Key code is `__builtin_va_start(args,a);` when `a` is not the last named arg; integration is error-path robustness.
