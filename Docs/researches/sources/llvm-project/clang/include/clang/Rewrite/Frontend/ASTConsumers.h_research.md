# Research: sources/llvm-project/clang/include/clang/Rewrite/Frontend/ASTConsumers.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/Rewrite/Frontend/ASTConsumers.h`
- Purpose: declarations for frontend AST consumers that perform rewriting-style outputs.
- Important symbols: `CreateObjCRewriter`, `CreateModernObjCRewriter`, `CreateHTMLPrinter`.
- Dependencies/integration/risk: ties rewriting consumers to `DiagnosticsEngine`, `LangOptions`, `Preprocessor`, and optional output streams; the ObjC rewriter APIs are explicitly runtime-specific/experimental.
