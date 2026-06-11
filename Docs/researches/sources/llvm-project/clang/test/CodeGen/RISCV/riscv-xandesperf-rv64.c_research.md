# Research: sources/llvm-project/clang/test/CodeGen/RISCV/riscv-xandesperf-rv64.c

Source group: `group-005179-75f2a54e8a08`
Grouped report: `Docs/researches/groups/group-005179-75f2a54e8a08_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/riscv-xandesperf-rv64.c`
- Purpose: builtin-level RV64 counterpart for Andes performance intrinsics.
- Important symbols/config: direct `_64` builtins lowering to `i64` LLVM intrinsics.
- Dependencies: `+xandesperf`.
- Integration role: confirms width-specific builtin selection on 64-bit targets.
- Risks: duplicated surface with wrapper tests and RV32 variant.
- Study notes: combined with the API tests, this forms a four-file matrix: builtin/API × RV32/RV64.
