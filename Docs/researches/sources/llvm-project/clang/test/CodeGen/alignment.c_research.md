# Research: sources/llvm-project/clang/test/CodeGen/alignment.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/alignment.c`
Purpose: mixed alignment regression suite for globals, reduced alignment via typedefs, vector/ext_vector types, casts, and huge stack allocations across ELF vs COFF. Important symbols/config: globals `a/b/test5`, typedefs `myint`, `packedfloat4/3`, `float4align64/16/2`, `BigVecTy`, and functions `test1`-`test7`; integration is attribute propagation into load/store/alloca alignment and target caps on huge alignment (`16384` vs `8192`). Risks/study notes: reduced typedef alignment and no-op casts are classic places to accidentally recover natural alignment.
