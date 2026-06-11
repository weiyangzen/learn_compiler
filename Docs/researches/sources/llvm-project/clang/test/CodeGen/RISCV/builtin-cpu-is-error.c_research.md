# Research: sources/llvm-project/clang/test/CodeGen/RISCV/builtin-cpu-is-error.c

Source group: `group-005178-7b7c45cb37b3`
Grouped report: `Docs/researches/groups/group-005178-7b7c45cb37b3_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/builtin-cpu-is-error.c`
- Purpose: negative test for `__builtin_cpu_is` validation on RISC-V.
- Important symbols/config: single call `__builtin_cpu_is("generic-rv64")`; `RUN` uses `not` and checks stderr.
- Dependencies/integration: frontend builtin name validation only.
- Observed behavior: unsupported CPU strings are rejected with `error: invalid cpu name for builtin`.
- Risks/study notes: this file documents the existence of a fixed accepted-name table rather than arbitrary target CPU strings.
