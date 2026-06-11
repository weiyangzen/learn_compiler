# Research: sources/llvm-project/clang/lib/Index/IndexingAction.cpp

Source group: `group-004944-d5deee9bf92f`
Grouped report: `Docs/researches/groups/group-004944-d5deee9bf92f_research.md`

## `sources/llvm-project/clang/lib/Index/IndexingAction.cpp`
- Purpose: wires Clang frontend parsing/preprocessing into the indexing pipeline by creating AST consumers, PP callbacks, and convenience entry points for AST units, top-level decl lists, macros, and serialized modules.
- Important symbols/configuration: `IndexPPCallbacks` reports macro define/undef/reference events; `IndexASTConsumer` owns `IndexingContext`, respects `IndexingOptions::DeferIndexingToEndOfTranslationUnit`, and allows skipping function bodies via a callback. Public factories include `createIndexingASTConsumer`, `createIndexingAction`, `indexASTUnit`, `indexTopLevelDecls`, `indexMacrosCallback`, and `indexModuleFile`.
- Dependencies: Clang frontend (`ASTFrontendAction`, `ASTConsumer`, `CompilerInstance`, `Preprocessor`, `ASTUnit`, `ASTReader`), `IndexDataConsumer`, and `IndexingContext`.
- Integration role: this file is the operational bridge from compiler execution to index events, both in normal frontend runs and standalone indexing APIs.
- Risks/study notes: macro indexing is duplicated across live preprocessor callbacks and explicit `PP.macros()` scans depending on entry point. Deferred indexing changes ordering and lifetime assumptions, and module macro indexing only reports definitions from the owning module file.
