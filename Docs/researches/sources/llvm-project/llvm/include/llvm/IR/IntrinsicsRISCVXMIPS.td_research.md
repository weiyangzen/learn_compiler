# Research: sources/llvm-project/llvm/include/llvm/IR/IntrinsicsRISCVXMIPS.td

Source group: `group-006212-abe69b139d5b`
Grouped report: `Docs/researches/groups/group-006212-abe69b139d5b_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsRISCVXMIPS.td`
- Purpose: tiny vendor-extension file exposing MIPS-branded RISC-V builtins.
- Important symbols/configuration: only three defs, all side-effecting no-memory barriers/hints: `int_riscv_mips_pause`, `..._ehb`, `..._ihb`, each with `ClangBuiltin` mapping and `IntrNoMem, IntrHasSideEffects`.
- Dependencies: only core intrinsic classes; no custom helpers.
- Integration role: gives Clang/LLVM IR named hooks for these instructions without introducing broader framework machinery.
- Risks: small file, but the `IntrHasSideEffects` flag is essential; dropping it would let optimizations erase or reorder barrier-like instructions.
- Study notes: this is purely declarative glue; there is no polymorphism or masking complexity here.
