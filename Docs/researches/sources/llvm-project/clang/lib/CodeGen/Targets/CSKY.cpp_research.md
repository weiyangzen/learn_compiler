# Research: sources/llvm-project/clang/lib/CodeGen/Targets/CSKY.cpp

Source group: `group-004896-9646807e7226`
Grouped report: `Docs/researches/groups/group-004896-9646807e7226_research.md`

## `sources/llvm-project/clang/lib/CodeGen/Targets/CSKY.cpp`
- Purpose: CSKY ABI lowering with separate GPR/FPR budgets, shared argument/return classification, and simple `va_arg`.
- Important symbols: `NumArgGPRs=4`, `NumArgFPRs=4`, `XLen=32`, runtime `FLen`, `classifyArgumentType`, `classifyReturnType`, `EmitVAArg`. Single-element structs collapse to the element type; small integrals extend to `XLen`.
- Dependencies/integration: depends on `getRecordArgABI`, floating-point register availability from `FLen`, and `emitVoidPtrVAArg` with slot size `XLen/8`.
- Risks/study notes: complex values under hard-float consume two FPRs when not returning; return classification reuses argument logic with smaller starting register budgets. Aggregate comments say split register/stack passing is delegated to backend after integer coercion.
