# Research: sources/llvm-project/clang/test/CodeGen/RISCV/riscv-v-lifetime.cpp

Source group: `group-005179-75f2a54e8a08`
Grouped report: `Docs/researches/groups/group-005179-75f2a54e8a08_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/riscv-v-lifetime.cpp`
- Purpose: regression test for lifetime marker emission around temporary RVV values bound to a reference.
- Important symbols/config: `Baz()` returns `vint32m1_t`; `Test()` binds `const vint32m1_t &a = Baz();` and returns `a`.
- Dependencies: `<riscv_vector.h>`, `+v`, `-disable-llvm-passes` to keep raw `llvm.lifetime.start/end`.
- Integration role: checks frontend/CodeGen create stack storage for the temporary scalable vector and bracket it with lifetime intrinsics.
- Risks: lifetime marker placement is optimization-sensitive; disabled passes intentionally stabilize this.
- Study notes: this is about temporary materialization and reference lifetime extension, not RVV arithmetic.
