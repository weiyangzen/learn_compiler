# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vsmul-out-of-range.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vsmul-out-of-range.c`
- Purpose: Negative semantic test that `vsmul` rejects immediate value `5` where the valid range is `[0, 3]`.
- Symbols/config: `-verify` run with vector/fp features; covers `vv`, `vx`, masked, and policy variants for `i32m1`.
- Integration/risk/study: This is the frontend guardrail for the `VXRM`-like control operand, not a codegen test. It pairs naturally with the EEW64 codegen files, which show a valid immediate path.
