# Research: sources/llvm-project/clang/unittests/AST/RawCommentForDeclTest.cpp

Source group: `group-006106-8eb2ac0a0f3c`
Grouped report: `Docs/researches/groups/group-006106-8eb2ac0a0f3c_research.md`

## `sources/llvm-project/clang/unittests/AST/RawCommentForDeclTest.cpp`
- Purpose: regression test for retrieving raw comments across redeclarations and definitions.
- Important symbols: `FoundComment` value type, `CollectCommentsAction`, and its `Consumer`, which enables `ParseAllComments` and records `getRawCommentForAnyRedecl()` results together with a simple definition flag.
- Dependencies/config: `ASTFrontendAction`, `DeclGroupRef`, `CompilerInstance`, and `tooling::runToolOnCode`; assertions use gMock `ElementsAre`.
- Integration/risk/study notes: only top-level `NamedDecl`s are collected, and `IsDefinition()` only special-cases `FunctionDecl` and `TagDecl`; the visible test confirms a comment attached to the defining redeclaration is found there, not on the prior prototype.
