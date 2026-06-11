# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vsmul-eew64-overloaded.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vsmul-eew64-overloaded.c`
- Purpose: Overloaded codegen test for 64-bit-element `vsmul`, separated because EEW=64 is only enabled with full `+v`.
- Symbols/config: `RUN` uses `riscv64 +v`; checks `llvm.riscv.vsmul{.mask}` for `i64m1/m2/m4/m8`, `vv`/`vx`, and masked forms. The builtin passes `__RISCV_VXRM_RNU`, which appears in IR as immediate `i64 0`; masked calls also carry policy literal `i64 3`.
- Integration/risk/study: This file validates overloaded builtin resolution plus rounding-mode lowering for the EEW64 subset. The separation from generic `vsmul.c` is an explicit configuration boundary worth remembering when debugging missing builtin availability.
