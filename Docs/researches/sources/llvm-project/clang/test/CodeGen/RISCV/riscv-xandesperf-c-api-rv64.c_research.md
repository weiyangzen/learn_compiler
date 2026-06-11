# Research: sources/llvm-project/clang/test/CodeGen/RISCV/riscv-xandesperf-c-api-rv64.c

Source group: `group-005179-75f2a54e8a08`
Grouped report: `Docs/researches/groups/group-005179-75f2a54e8a08_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/riscv-xandesperf-c-api-rv64.c`
- Purpose: RV64 version of the Andes performance-extension C API wrapper test.
- Important symbols/config: same wrappers but `_64` forms; expects `@llvm.riscv.nds.*.i64`.
- Dependencies: `<riscv_nds.h>`, `+xandesperf`.
- Integration role: confirms XLEN-specific overload selection in the public API.
- Risks: same as RV32 case, plus duplicated maintenance.
- Study notes: together with the RV32 file, this shows the API is split by explicit width, not by generic typedef polymorphism.
