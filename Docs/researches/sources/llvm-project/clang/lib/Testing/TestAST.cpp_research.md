# Research: sources/llvm-project/clang/lib/Testing/TestAST.cpp

Source group: `group-005006-8ec6955c74f9`
Grouped report: `Docs/researches/groups/group-005006-8ec6955c74f9_research.md`

## `sources/llvm-project/clang/lib/Testing/TestAST.cpp`
Purpose: constructs an in-memory `CompilerInstance`/AST for tests, captures diagnostics, and keeps the AST alive after frontend execution. Important symbols: local `StoreDiagnostics`, `createMissingComponents`, and `TestAST` lifecycle methods (`TestAST` ctor, `clear`, move ops, dtor). Dependencies/integration: uses `CompilerInvocation::CreateFromArgs`, `SyntaxOnlyAction` or injected actions, in-memory VFS/files, gtest failure reporting, and test-language argument helpers. Risks/study notes: recovery path intentionally creates empty components if parsing exits early, so tests get an empty AST instead of a crash. Cleanup is delicate: `EndSourceFile` is partially emulated to keep `ASTContext` alive until `clear()` detaches the preprocessor and finally destroys the action/AST.
