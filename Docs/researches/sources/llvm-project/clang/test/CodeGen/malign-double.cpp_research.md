# Research: sources/llvm-project/clang/test/CodeGen/malign-double.cpp

Source group: `group-005769-b7acb3fbb030`
Grouped report: `Docs/researches/groups/group-005769-b7acb3fbb030_research.md`

## `sources/llvm-project/clang/test/CodeGen/malign-double.cpp`
Purpose: checks i386 layout effects of `-malign-double` on struct/union ABI. Global constants such as `S4_align`, `S4_size`, `S6_align`, and field-offset globals encode `__alignof`, `sizeof`, and offsetof-like results, with `CHECK-ON` versus `CHECK-OFF` showing the changed alignment and padding for embedded `double`. Integration role: this protects record layout computation and IR constant emission under an ABI-affecting frontend flag. Risk: record-layout regressions here would be binary incompatible, so the test’s exact constants matter.
