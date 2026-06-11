# Research: sources/llvm-project/clang/lib/Tooling/RefactoringCallbacks.cpp

Source group: `group-005009-8f97c4c16e5b`
Grouped report: `Docs/researches/groups/group-005009-8f97c4c16e5b_research.md`

## `sources/llvm-project/clang/lib/Tooling/RefactoringCallbacks.cpp`
- Purpose: generic AST-matcher-based refactoring callback framework that accumulates `tooling::Replacement`s per translation unit.
- Important symbols: `RefactoringCallback` owns a `Replacements` set; `ASTMatchRefactorer` registers dynamic matchers and creates `RefactoringASTConsumer`; helper callbacks implement concrete transformations: `ReplaceStmtWithText`, `ReplaceStmtWithStmt`, `ReplaceIfStmtWithItsBody`, `ReplaceNodeWithTemplate`.
- Dependencies: AST Matchers, `Lexer::getSourceText`, `tooling::Replacement`, and `DynTypedMatcher`.
- Integration: match callbacks generate replacements into their own local set, and `RefactoringASTConsumer::HandleTranslationUnit()` flushes them into the shared `FileToReplaces` map.
- Risks: error handling is inconsistent and often fatal or assert-based. Template parsing in `ReplaceNodeWithTemplate::create()` is hand-rolled and only supports literals, `$$`, and `${id}` placeholders. Missing bound nodes trigger `report_fatal_error`.
- Study notes: this is infrastructure rather than a specific refactoring; it provides a reusable “match then rewrite” layer independent of the rename-specific code.
