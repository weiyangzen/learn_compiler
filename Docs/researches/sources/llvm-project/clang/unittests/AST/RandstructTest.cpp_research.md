# Research: sources/llvm-project/clang/unittests/AST/RandstructTest.cpp

Source group: `group-006106-8eb2ac0a0f3c`
Grouped report: `Docs/researches/groups/group-006106-8eb2ac0a0f3c_research.md`

## `sources/llvm-project/clang/unittests/AST/RandstructTest.cpp`
- Purpose: validates structure field-layout randomization semantics, diagnostics, and invariants for `randomize_layout` / `no_randomize_layout`.
- Important symbols: helpers `makeAST()`, `getRecordDeclFromAST()`, `getFieldNamesFromRecord()`, `isSubsequence()`, `recordsEqual()`, and `declCount()`; `makeAST()` compares seed-string and seed-file driven randomization.
- Dependencies/config: `Randstruct.h`, `ASTUnit`, `RecordLayout`, command-line test args, temp seed-file creation, and matcher helpers from `DeclMatcher.h`.
- Integration/risk/study notes: good coverage of packed structs, flexible-array members, adjacent bitfields, unions, anonymous aggregates, and auto-randomization for function-pointer structs; visible helper bug: `recordsEqual()` looks up the RHS record in the LHS AST context, weakening the intended cross-AST comparison.
