# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/RISCV/riscv-zknh.c

Source group: `group-005065-517b6767c829`
Grouped report: `Docs/researches/groups/group-005065-517b6767c829_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/RISCV/riscv-zknh.c`
Purpose: tests RISC-V crypto hash helper builtins for SHA-256 schedule/sigma operations.

Important symbols/configuration: feature `+zknh`; functions cover `sha256sig0`, `sha256sig1`, `sha256sum0`, `sha256sum1`. CIR and LLVM both expect target intrinsics `llvm.riscv.sha256*`.

Dependencies/integration role: validates mapping from Clang crypto builtins to backend intrinsics shared by CIR and OGCG.

Risks/study notes: all functions are unary `u32 -> u32`, so intrinsic spelling is the only real differentiator. Good file to study naming consistency in the RISC-V crypto builtin family.
