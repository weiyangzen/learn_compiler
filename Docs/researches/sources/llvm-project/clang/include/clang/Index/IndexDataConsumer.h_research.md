# Research: sources/llvm-project/clang/include/clang/Index/IndexDataConsumer.h

Source group: `group-004803-90130392681e`
Grouped report: `Docs/researches/groups/group-004803-90130392681e_research.md`

## `sources/llvm-project/clang/include/clang/Index/IndexDataConsumer.h`
- Purpose: abstract sink for indexing callbacks from AST/preprocessor traversals.
- Important symbols: optional initialization hooks, `setPreprocessor`, and handlers for decl occurrences, macro occurrences, and module occurrences; `ASTNodeInfo` supplies extra semantic context around a decl occurrence.
- Dependencies/integration/risk/study notes: designed for early-abort capable indexing (`bool` return from handlers). This is the core plugin/customization seam for tooling built on Clang’s indexer.
