# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/systemz-abi.cpp

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/systemz-abi.cpp`
- Purpose: C++ companion ABI test focused on record classification differences from C, especially float-like aggregates in classes and the effect of empty members/bases.
- Important symbols/config: `agg_float_class`, `agg_double_class`, `agg_float_cpp`, and the `empty`/`[[no_unique_address]]` variants check when a class remains homogeneous enough to use FP registers. `SOFT-FLOAT` verifies integer-register lowering under soft float.
- Dependencies/integration: uses C++ mangled names in `CHECK-LABEL` patterns, so it validates both ABI classification and name mangling shape. It complements `systemz-abi.c` by exercising C++-only layout semantics.
- Risks/study notes: the `[[no_unique_address]]` cases encode a subtle policy boundary: empty subobjects normally break homogeneity, but marked ones may be ignored except for arrays. If Clang record-layout or ABI classification rules shift, these are likely regression points.
