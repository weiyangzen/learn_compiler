# Research: sources/llvm-project/clang/test/CodeGen/ms_struct-long-double.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms_struct-long-double.c`
Purpose: tests layout dumping and diagnostics for `__ms_struct__` with `long double` on non-MS targets. `ldb_struct` should lay out as `char` at 0 and `long double` at offset 4, but Linux without `-Wno-incompatible-ms-struct` must error because non-power-of-two fundamental sizes cannot match MS layout. Integration role is semantic guarding of impossible compatibility; risk is false claims of MS-compatible layout.
