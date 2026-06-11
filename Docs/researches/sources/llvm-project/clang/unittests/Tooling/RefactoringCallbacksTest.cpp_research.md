# Research: sources/llvm-project/clang/unittests/Tooling/RefactoringCallbacksTest.cpp

Source group: `group-006129-4088d5f0924a`
Grouped report: `Docs/researches/groups/group-006129-4088d5f0924a_research.md`

## `sources/llvm-project/clang/unittests/Tooling/RefactoringCallbacksTest.cpp`
Purpose: tests ASTMatcher-driven refactoring callbacks and replacement templates. Key symbols: `expectRewritten`, `ASTMatchRefactorer`, callbacks `ReplaceStmtWithText`, `ReplaceStmtWithStmt`, `ReplaceIfStmtWithItsBody`, `ReplaceNodeWithTemplate::create`, and `ExpectStringError`. Deps: `RefactoringCallbacks.h`, AST matchers, rewrite context, replacement application. Role: locks down rewrite behavior in ordinary code, called vs uncalled macros, if-body extraction, and template-substitution syntax/error messages. Risks/study notes: template-error strings are asserted verbatim, so parser wording changes will break tests even if functionality is unchanged.
