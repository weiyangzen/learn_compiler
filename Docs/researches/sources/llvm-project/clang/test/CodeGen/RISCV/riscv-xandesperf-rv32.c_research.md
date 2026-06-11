# Research: sources/llvm-project/clang/test/CodeGen/RISCV/riscv-xandesperf-rv32.c

Source group: `group-005179-75f2a54e8a08`
Grouped report: `Docs/researches/groups/group-005179-75f2a54e8a08_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/riscv-xandesperf-rv32.c`
- Purpose: builtin-level RV32 test for Andes performance intrinsics.
- Important symbols/config: direct builtins `__builtin_riscv_nds_ffb_32`, `ffzmism_32`, `ffmism_32`, `flmism_32`.
- Dependencies: `+xandesperf`; checks use `CHECK-RV32`.
- Integration role: isolates core builtin lowering independent of header wrappers.
- Risks: narrow but exact intrinsic naming contract.
- Study notes: good minimal mapping reference from builtin names to LLVM intrinsic names.
