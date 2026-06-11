# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vmulhsu.c

Source group: `group-005708-0a4de85fed5f`
Grouped report: `Docs/researches/groups/group-005708-0a4de85fed5f_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vmulhsu.c`
Purpose: named-builtin equivalent of the previous file. Important symbols/config: explicit `__riscv_vmulhsu_v{v,x}_*` and masked forms across `i8/i16/i32` LMUL families, lowered under `+zve32x`. Dependencies/integration: validates direct builtin spellings and IR mapping for mixed signed/unsigned multiply-high. Risks/study notes: largely generated coverage; mask type to LMUL pairing is still worth studying because it encodes RVV ABI conventions.
