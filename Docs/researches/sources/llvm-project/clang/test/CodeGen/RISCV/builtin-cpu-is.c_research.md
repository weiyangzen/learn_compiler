# Research: sources/llvm-project/clang/test/CodeGen/RISCV/builtin-cpu-is.c

Source group: `group-005178-7b7c45cb37b3`
Grouped report: `Docs/researches/groups/group-005178-7b7c45cb37b3_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/builtin-cpu-is.c`
- Purpose: positive codegen test for `__builtin_cpu_is` against recognized RISC-V CPU names.
- Important symbols/config: functions for `"veyron-v1"`, `"spacemit-x60"`, `"sifive-p550"`; `RUN` pipes through `opt -passes=mem2reg` to stabilize the IR.
- Dependencies/integration: reads `@__riscv_cpu_model` and compares hashed/encoded fields stored at offsets 0, 8, and 16.
- Observed behavior: each builtin expands to a conjunction of integer comparisons against the model structure rather than a library call. The checked constants are opaque identifiers for vendor/uarch strings.
- Risks/study notes: this is tightly coupled to the internal layout/encoding of `__riscv_cpu_model`. The test is valuable for frontend lowering shape, but the magic constants are not self-describing and are brittle by design.
