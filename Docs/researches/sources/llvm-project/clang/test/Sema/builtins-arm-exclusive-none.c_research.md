# Research: sources/llvm-project/clang/test/Sema/builtins-arm-exclusive-none.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/builtins-arm-exclusive-none.c`
Purpose: negative Sema coverage for Armv6-M, where exclusive load/store builtins are entirely unavailable. The `RUN` line fixes `thumbv6m` and `-verify`, and the four helpers exercise `__builtin_arm_ldrex`, `strex`, `ldrexd`, and `strexd` across several pointee types. Integration role: this is architecture-gating coverage for Clang’s ARM builtin availability checks, not IR/codegen. Risk/study note: all cases expect the same architecture-level error, so this file mainly guards target feature rejection rather than type-system nuances.
