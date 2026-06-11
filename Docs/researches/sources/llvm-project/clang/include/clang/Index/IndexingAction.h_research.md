# Research: sources/llvm-project/clang/include/clang/Index/IndexingAction.h

Source group: `group-004803-90130392681e`
Grouped report: `Docs/researches/groups/group-004803-90130392681e_research.md`

## `sources/llvm-project/clang/include/clang/Index/IndexingAction.h`
- Purpose: factory and utility APIs for running Clang indexing over ASTs, decl lists, macros, or module files.
- Important symbols: `createIndexingASTConsumer`, `createIndexingAction`, `indexASTUnit`, `indexTopLevelDecls`, `indexMacrosCallback`, and `indexModuleFile`.
- Dependencies/integration/risk/study notes: integrates `IndexDataConsumer`, `IndexingOptions`, `Preprocessor`, `ASTReader`, and frontend actions. This header shows the indexer can operate both online during compilation and offline over existing AST/module structures.
