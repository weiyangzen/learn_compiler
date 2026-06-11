# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-vector-subscript-ops.c

Source group: `group-005145-c571804d9776`
Grouped report: `Docs/researches/groups/group-005145-c571804d9776_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-vector-subscript-ops.c`

- Purpose: verifies SVE vector subscript syntax (`a[b]`) for element reads and writes on scalable vectors.
- Important configuration: same SVE/AArch64 CodeGen pipeline as above, plus `<stddef.h>` for `size_t`.
- Important symbols: `subscript_*` readers for integer and floating-point SVE types; `subscript_write_float32` and `subscript_read_write_float32` cover assignment and read-modify-write.
- Dependencies and lowering: read access lowers to `extractelement`; writes lower to `insertelement`; read-modify-write does extract, arithmetic, then insert.
- Integration role: regression coverage for Clang’s subscript operator support on `arm_sve.h` vector types, not just arithmetic operators.
- Risks/study notes: visible coverage is narrower than the shift/arithmetic files: no i8 cases, no bool vectors, and write tests only for `svfloat32_t`. Bounds behavior is not tested; the index is passed straight to IR as `i64`.
