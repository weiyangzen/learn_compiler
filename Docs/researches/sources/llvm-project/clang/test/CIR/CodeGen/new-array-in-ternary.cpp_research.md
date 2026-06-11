# Research: sources/llvm-project/clang/test/CIR/CodeGen/new-array-in-ternary.cpp

Source group: `group-005059-cbbde0b53228`
Grouped report: `Docs/researches/groups/group-005059-cbbde0b53228_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/new-array-in-ternary.cpp`
- Purpose: tests array-new inside ternary expressions, including EH cleanup for array construction/destruction paths.
- Important symbols/configuration: `DoubleAPFloat::DoubleAPFloat()` and `pickRef(bool)`; CIR uses `cir.ternary` and, under exceptions, active flags and nested `cir.cleanup.scope` to selectively run destructors and `delete[]`.
- Dependencies/integration: combines conditional-expression lowering with array cookie/data-pointer semantics and exception-safe cleanup ordering.
- Risks/study notes: this file is valuable because the array-new branch is embedded in an expression, so cleanup state must survive SSA/phi-style merging without leaking or double-deleting.
