# Research: sources/llvm-project/clang/test/CodeGen/homogeneous-aggregates.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/homogeneous-aggregates.c`
Purpose: ABI classification test for homogeneous FP aggregates across Arm AAPCS and PowerPC, including zero-width bit-field edge cases and C versus C++ differences. Important symbols are structs `Floats`, `Doubles`, `Mixed`, `FloatsBF`, `DoublesBF` and handlers `Handle*`; checks compare IR signatures rather than bodies. Dependencies are target ABI lowering, source-language mode, and `extern "C"` neutrality. Integration role is high-value ABI coverage; the notable study point is the divergence between Arm “after layout” logic and PowerPC’s language-sensitive behavior.
