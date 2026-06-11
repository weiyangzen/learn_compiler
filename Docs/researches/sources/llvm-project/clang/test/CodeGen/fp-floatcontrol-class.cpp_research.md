# Research: sources/llvm-project/clang/test/CodeGen/fp-floatcontrol-class.cpp

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/fp-floatcontrol-class.cpp`
Purpose: verifies `#pragma float_control(except, on/off)` interaction with C++ class member initializers. Symbols are classes `ON` and `OFF`, each with in-class initializer `float w = 2 + y() * z();`, and global instances `on`/`off`; `FileCheck` distinguishes constrained strict intrinsics versus normal FP ops in generated constructors. Dependencies are `-ffp-contract=on`, x86_64 Linux codegen, and constructor emission for nontrivial initializers. Integration role is narrow but important: class-scope pragma state must influence constructor-generated initializer code, and the risk is applying the wrong exception mode to initializer expressions.
