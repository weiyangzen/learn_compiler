# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvb-intrinsics/riscv32-zbb-error.c

Source group: `group-005180-d7906b6160d0`
Grouped report: `Docs/researches/groups/group-005180-d7906b6160d0_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvb-intrinsics/riscv32-zbb-error.c`
- Purpose: Negative test ensuring 64-bit Zbb builtin use is rejected on RV32.
- Important symbols: `orc_b_64` calls `__builtin_riscv_orc_b_64` and expects a diagnostic requiring `zbb,64bit`.
- Dependencies/config: Uses `-S -verify` with `expected-error` comments instead of `FileCheck`.
- Integration role: Guards frontend feature gating and width checks, not code generation.
- Risks/study notes: Small but important: without tests like this, cross-width builtin declarations in headers can accidentally become accepted and fail later in lowering.
