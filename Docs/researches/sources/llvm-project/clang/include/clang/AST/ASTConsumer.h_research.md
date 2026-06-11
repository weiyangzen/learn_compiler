# Research: sources/llvm-project/clang/include/clang/AST/ASTConsumer.h

Source group: `group-004762-91e7f7fbcf50`
Grouped report: `Docs/researches/groups/group-004762-91e7f7fbcf50_research.md`

## `sources/llvm-project/clang/include/clang/AST/ASTConsumer.h`
- Purpose: defines the callback interface between AST production and AST consumers.
- Important symbols: `ASTConsumer` virtual hooks such as `Initialize`, `HandleTopLevelDecl`, `HandleTranslationUnit`, `HandleTagDeclDefinition`, `HandleImplicitImportDecl`, `HandleVTable`, `GetASTMutationListener`, `shouldSkipFunctionBody`.
- Dependencies: only forward declarations; intentionally lightweight.
- Integration role: parser, deserializer, and semantic analysis drive these callbacks so tooling/plugins/codegen-like clients can observe or act on AST events without owning AST construction.
- Visible risks: many hooks have permissive defaults; forgetting to override the right callback can silently miss data. `HandleTopLevelDecl`’s return value can abort parsing.
- Study notes: the `SemaConsumer` friendship and `SemaConsumer` flag show this interface is also used by semantic-analysis-aware consumers, not just read-only AST walkers.
