# Research: sources/llvm-project/clang/include/clang/AST/PrettyDeclStackTrace.h

Source group: `group-004773-942805d85e8c`
Grouped report: `Docs/researches/groups/group-004773-942805d85e8c_research.md`

## `sources/llvm-project/clang/include/clang/AST/PrettyDeclStackTrace.h`
Crash-diagnostics helper: `PrettyDeclStackTraceEntry` extends `llvm::PrettyStackTraceEntry` to print declaration context when Clang crashes during decl processing. It stores `ASTContext`, `Decl*`, `SourceLocation`, and a message, with formatting deferred to `print(raw_ostream&)`. Dependencies are lightweight and diagnostic-oriented. Study note: useful for debugging compiler crashes, not AST semantics.
