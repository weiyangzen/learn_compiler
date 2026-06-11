# Research: sources/llvm-project/clang/test/CodeGen/RISCV/riscv-xandesperf-c-api-rv32.c

Source group: `group-005179-75f2a54e8a08`
Grouped report: `Docs/researches/groups/group-005179-75f2a54e8a08_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/riscv-xandesperf-c-api-rv32.c`
- Purpose: checks Andes performance-extension C API wrappers on RV32.
- Important symbols/config: `<riscv_nds.h>` wrappers `__riscv_nds_ffb_32`, `ffzmism_32`, `ffmism_32`, `flmism_32`.
- Dependencies: `+xandesperf`; `FileCheck` matches LLVM intrinsics `@llvm.riscv.nds.*.i32`.
- Integration role: validates vendor header surface for 32-bit operand width selection.
- Risks: intrinsic naming and type suffixes are tightly asserted.
- Study notes: all four operations are emitted as direct intrinsic calls, indicating no extra semantic lowering in Clang.
