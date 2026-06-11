# Research: sources/llvm-project/clang/include/clang/Testing/TestAST.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Testing/TestAST.h`
- Lightweight test-only wrapper for building and owning a parsed Clang AST as a local object, instead of going through production `ASTConsumer` lifetimes.
- `TestInputs` configures code, language, virtual include files, working dir, file name, diagnostics policy, and custom frontend action; `TestAST` exposes `ASTContext`, `Sema`, `SourceManager`, `Preprocessor`, and collected `StoredDiagnostic`s.
- Risk/study note: constructor reports critical setup failures as unit-test failures and may leave empty internals, so users rely on the wrapper’s testing contract rather than normal error handling.
