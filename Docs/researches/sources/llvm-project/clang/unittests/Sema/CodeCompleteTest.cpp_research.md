# Research: sources/llvm-project/clang/unittests/Sema/CodeCompleteTest.cpp

Source group: `group-006127-8ae6a91d0c22`
Grouped report: `Docs/researches/groups/group-006127-8ae6a91d0c22_research.md`

## `sources/llvm-project/clang/unittests/Sema/CodeCompleteTest.cpp`
- Purpose: regression-tests code-completion result metadata, visited namespace sets, and preferred-type inference heuristics in Sema.
- Important symbols: `CompletionContext`, `CompletedFunctionDecl`, `SaveCompletedFunctions`, `VisitedContextFinder`, `CodeCompleteAction`, `offsetToPosition`, `runCompletion`, and helpers that use `llvm::Annotations`.
- Dependencies/integration: drives real Clang code completion through `runToolOnCodeWithArgs`, `CodeCompleteConsumer`, `Sema`, and AST context type-printing. The tests encode many heuristics: callable-vs-not-callable member completion, visited namespaces for qualified/unqualified lookup, and preferred types across expressions/statements.
- Risks/study notes: assertions use exact type spellings like `_Bool`, `const int *`, and target-dependent `ptrdiff_t`, so platform differences are explicitly accounted for only in limited spots. This file is a dense semantic spec for completion heuristics rather than pure parser behavior.
