# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vmulhsu-overloaded.c

Source group: `group-005708-0a4de85fed5f`
Grouped report: `Docs/researches/groups/group-005708-0a4de85fed5f_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vmulhsu-overloaded.c`
Purpose: positive IRGen coverage for overloaded mixed signed/unsigned high-half multiply on `i8/i16/i32` element widths under `+zve32x`. Important symbols/config: generic `__riscv_vmulhsu` is used with signed vector and unsigned vector/scalar operands, plus mask variants; FileCheck matches `llvm.riscv.vmulhsu*`. Dependencies/integration: checks that overload resolution preserves signedness and scalar-width typing across many LMULs. Risks/study notes: easy area for accidental signedness regressions, so the breadth of the matrix matters more than any single function.
