# Research: sources/llvm-project/clang/test/CodeGen/builtinshufflevector2.c

Source group: `group-005759-8884ab781fad`
Grouped report: `Docs/researches/groups/group-005759-8884ab781fad_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtinshufflevector2.c`
Purpose: tests two shufflevector forms: dynamic-mask lowering via extract/insert sequences and constant-mask lowering via direct `shufflevector`, including poison lane support. Important symbols/configuration: `float4`, `uint4`, functions `clang_shufflevector_v_v`, `_c`, and `_poison`; comments call out a historical bug where insertion used the selected lane index instead of the destination position. Dependencies/integration: pure IR-shape regression test with FileCheck. Risks/study notes: the dynamic form is the interesting part because it is not representable as a constant `shufflevector`; poison handling for `-1` is also explicitly validated.
