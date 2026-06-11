# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/RISCV/riscv-zbb.c

Source group: `group-005065-517b6767c829`
Grouped report: `Docs/researches/groups/group-005065-517b6767c829_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/RISCV/riscv-zbb.c`
Purpose: regression coverage for RISC-V Zbb builtins lowering in CIR and LLVM.

Important symbols/configuration: runs for `riscv32`/`riscv64` with `+zbb`; tests `__builtin_riscv_orc_b_{32,64}`, `__builtin_riscv_clz_{32,64}`, and `__builtin_riscv_ctz_{32,64}` guarded by `__riscv_xlen == 64` where needed. CIR uses either direct ops (`cir.clz`, `cir.ctz`) or `cir.call_llvm_intrinsic "riscv.orc.b"`; LLVM maps to `llvm.riscv.orc.b.*`, `llvm.ctlz.*`, `llvm.cttz.*`.

Dependencies/integration role: ties Clang builtin recognition to target-feature-gated RISC-V intrinsic emission. It also shows CIR sometimes canonicalizes to generic IR ops instead of target-specific calls.

Risks/study notes: width-conditional compilation is essential; do not assume 64-bit coverage exists in rv32 runs. `clz/ctz` use `is_zero_undef = false`, which is a semantic detail worth preserving.
