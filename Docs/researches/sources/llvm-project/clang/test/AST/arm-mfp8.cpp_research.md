# Research: sources/llvm-project/clang/test/AST/arm-mfp8.cpp

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/arm-mfp8.cpp`
Purpose: verifies that builtin type `__mfp8` is accepted and printed correctly across namespace, function, class, and template-specialization contexts for AArch64/Arm with `-target-feature -fp8`. Important symbols are `func1n`, class `C1`, template `S1`, and fields/params using cv-qualified `__mfp8`; dependencies are the registered Arm/AArch64 targets and AST dump output; risk is target-feature sensitivity and potential churn if `__mfp8` semantics or pretty-printing change.
