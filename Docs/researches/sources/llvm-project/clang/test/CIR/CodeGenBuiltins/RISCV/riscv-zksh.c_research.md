# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/RISCV/riscv-zksh.c

Source group: `group-005065-517b6767c829`
Grouped report: `Docs/researches/groups/group-005065-517b6767c829_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/RISCV/riscv-zksh.c`
Purpose: tests RISC-V SM3 permutation builtins.

Important symbols/configuration: feature `+zksh`; unary functions `test_builtin_sm3p0` and `test_builtin_sm3p1` map to `llvm.riscv.sm3p0/p1`. CIR coverage is again direct `cir.call_llvm_intrinsic`.

Dependencies/integration role: part of the crypto builtin coverage matrix, validating that CIR and OGCG agree on target intrinsic selection.

Risks/study notes: very narrow mapping test; no immediate arguments or width variants. Useful mainly as a regression guard for builtin registration and naming.
