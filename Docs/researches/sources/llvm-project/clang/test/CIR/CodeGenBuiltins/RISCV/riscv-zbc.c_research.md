# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/RISCV/riscv-zbc.c

Source group: `group-005065-517b6767c829`
Grouped report: `Docs/researches/groups/group-005065-517b6767c829_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/RISCV/riscv-zbc.c`
Purpose: tests carry-less multiply builtin lowering for the RISC-V Zbc extension.

Important symbols/configuration: feature-gated with `+zbc`; coverage includes `__builtin_riscv_clmul_*`, `clmulh_*`, and `clmulr_*`, split by XLEN. CIR uses `"clmul"` for the base form and target-named intrinsics for `clmulh/r`; LLVM/OGCG check `llvm.clmul.*`, `llvm.riscv.clmulh.*`, and `llvm.riscv.clmulr.*`.

Dependencies/integration role: validates both generic and target-specific intrinsic selection across CIR and OGCG. It is a compact check that builtin dispatch varies by operation and width.

Risks/study notes: mixed intrinsic naming is intentional and easy to regress if CIR tries to normalize too aggressively. 32-bit-only and 64-bit-only sections should be read as separate ABI surfaces.
