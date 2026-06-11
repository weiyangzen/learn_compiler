# Research: sources/llvm-project/clang/test/CodeGen/arm-bitfield-alignment.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-bitfield-alignment.c`
Purpose: validates bitfield layout and load width differences for ARM32 versus AArch64. The struct `T` has mixed-width bitfields, and checks cover both dumped layout metadata (`CGBitFieldInfo`) and emitted IR, including ARM32 using `{ i32, i8 }` storage while AArch64 packs into `i64`. Integration role is ABI/layout correctness; risk is silent record-layout drift that would break interop even if source semantics still compile.
