# Research: sources/llvm-project/clang/test/Sema/PowerPC/builtins-ecc-error.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/PowerPC/builtins-ecc-error.c`
Purpose: negative coverage for future-vector ECC-style builtins such as `__builtin_xxmulmul*` and `__builtin_xxssumudm*`. Important variables are `vuca`, `vucb`, `vucc`, and `ia`, used to trigger range and constant-integer failures plus missing-feature diagnostics on `pwr10`. Role: ensures the frontend enforces both feature bits and immediate constraints.
