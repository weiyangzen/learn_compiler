# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/RISCV/riscv-zbkx.c

Source group: `group-005065-517b6767c829`
Grouped report: `Docs/researches/groups/group-005065-517b6767c829_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/RISCV/riscv-zbkx.c`
Purpose: tests RISC-V Zbkx permutation builtins `xperm4` and `xperm8`.

Important symbols/configuration: compiled for rv32/rv64 with `+zbkx`; each width has dedicated functions `test_builtin_xperm4_*` and `test_builtin_xperm8_*`. CIR checks `cir.call_llvm_intrinsic "riscv.xperm4"` / `"riscv.xperm8"`; LLVM/OGCG expect corresponding `llvm.riscv.xperm*.i{32,64}` calls.

Dependencies/integration role: validates target-specific intrinsic naming and width specialization for permutation builtins. This is pure lowering coverage with no extra frontend transformations.

Risks/study notes: because both operands have same type and both operations are structurally similar, copy/paste regressions are plausible; the intrinsic name is the distinguishing detail.
