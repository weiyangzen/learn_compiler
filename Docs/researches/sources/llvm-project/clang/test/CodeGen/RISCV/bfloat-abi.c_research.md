# Research: sources/llvm-project/clang/test/CodeGen/RISCV/bfloat-abi.c

Source group: `group-005178-7b7c45cb37b3`
Grouped report: `Docs/researches/groups/group-005178-7b7c45cb37b3_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/bfloat-abi.c`
- Purpose: ABI test for returning and passing structs containing `__bf16` fields on RISC-V 32-bit and 64-bit targets.
- Important symbols/config: small aggregate types `bfloat1` through `bfloat5`, plus mixed `float`/`__bf16` structs; functions `h1`..`h5`, `fh`, `fh2`, `fh3`, `hf`, `h2f`; `RUN` compares `riscv64` vs `riscv32`.
- Dependencies/integration: relies on Clang’s aggregate ABI lowering and emitted LLVM coercions (`i16`, `i32`, `i48`, `i64`, `[2 x i32]`, `[2 x i64]`, or `sret`). `llvm.memcpy` appears for odd-sized packed returns like 6 or 10 bytes.
- Observed behavior: RV64 returns many small bf16 aggregates in integer scalars or small integer arrays; RV32 often falls back earlier to `[2 x i32]` or explicit `sret`. Mixed float/bfloat layouts preserve alignment padding, visible in store alignments and returned coercion sizes.
- Risks/study notes: the interesting cases are not arithmetic but packing and alignment. Odd-sized aggregates (`bfloat3`, `bfloat5`, `floatbfloat3`) are the ABI stress points; memcpy-based coercion indicates the backend ABI wants a widened return container rather than direct fieldwise returns.
