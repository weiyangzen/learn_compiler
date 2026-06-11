# Research: sources/llvm-project/clang/test/CodeGen/fp-floatcontrol-stack.cpp

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/fp-floatcontrol-stack.cpp`
Purpose: stress test for nested `#pragma float_control(push/pop)` state stacking across functions, class initializers, and separate command-line FP modes. Key symbols are the macro-generated functions `fun_default`, `exc_on`, `exc_pop`, `precise_on/off/...`, plus classes `ON` and `OFF`, and `MyComplex::operator+`; checks focus on function attrs like `strictfp`, constrained intrinsics, `llvm.fmuladd`, and fast-math flags. Dependencies are preprocessor mode selection (`DEFAULT`, `EBSTRICT`, `FAST`, `NOHONOR`), IRBuilder FP option propagation, and constructor emission. Risks/study notes: this file is about state restoration correctness; if push/pop handling drifts, later functions inherit the wrong exception or precision behavior.
