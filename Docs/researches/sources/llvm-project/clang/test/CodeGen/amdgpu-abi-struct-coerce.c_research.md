# Research: sources/llvm-project/clang/test/CodeGen/amdgpu-abi-struct-coerce.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/amdgpu-abi-struct-coerce.c`
Purpose: large ABI characterization test for AMDGPU aggregate coercion, especially the rule that structs made only of sub-32-bit integers may be packed into integer registers, while floats/full-width ints preserve typed structure. Important symbols/config: many aggregate-return helpers across plain structs, nested structs, arrays, unions, bitfields, `_Bool`, `__fp16`, `__bf16`, vectors, and padding cases; integration is AMDGPU ABI lowering of parameter/return coercions. Risks/study notes: the file is essentially executable specification for a nuanced coercion algorithm; mixed-type and nested cases are the most regression-prone.
