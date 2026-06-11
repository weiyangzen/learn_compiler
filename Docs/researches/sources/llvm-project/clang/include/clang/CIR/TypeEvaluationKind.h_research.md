# Research: sources/llvm-project/clang/include/clang/CIR/TypeEvaluationKind.h

Source group: `group-004799-2b9fe78073d2`
Grouped report: `Docs/researches/groups/group-004799-2b9fe78073d2_research.md`

## `sources/llvm-project/clang/include/clang/CIR/TypeEvaluationKind.h`
Purpose: local copy of Clang codegen’s type evaluation kind enum for CIR codegen use. Important symbol: `enum TypeEvaluationKind { TEK_Scalar, TEK_Complex, TEK_Aggregate }`. Dependencies: none. Integration role: avoids depending on `clang/lib/CodeGen/CodeGenFunction.h` internals while preserving shared classification vocabulary. Risks/study notes: copied enums can drift if upstream semantics change, though this one is intentionally minimal.
