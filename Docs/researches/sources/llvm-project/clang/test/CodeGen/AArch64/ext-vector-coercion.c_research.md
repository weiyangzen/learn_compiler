# Research: sources/llvm-project/clang/test/CodeGen/AArch64/ext-vector-coercion.c

Source group: `group-005103-af361b4d6523`
Grouped report: `Docs/researches/groups/group-005103-af361b4d6523_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/ext-vector-coercion.c`
Purpose: tests ABI coercion and IR lowering for a struct containing a 3-lane ext-vector in a union.
Important symbols/configuration: `float3`, `struct Vec3`, and `add(struct Vec3 a)`. Target is `arm64-apple-macosx`; vector support comes from `ext_vector_type(3)`.
Dependencies/integration role: shows that the struct is passed/returned as `i128`, loaded as `<4 x float>`, narrowed with `shufflevector` to logical `<3 x float>`, then widened back to padded `<4 x float>` storage for the return value.
Risks/study notes: the test depends on 16-byte-aligned padded storage for a 3-element vector and on a specific union layout. Good study target for understanding how non-power-of-two vector widths are represented in ABI-facing IR.
