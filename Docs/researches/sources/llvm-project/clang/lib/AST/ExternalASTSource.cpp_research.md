# Research: sources/llvm-project/clang/lib/AST/ExternalASTSource.cpp

Source group: `group-004832-e78fde4d06ff`
Grouped report: `Docs/researches/groups/group-004832-e78fde4d06ff_research.md`

## `sources/llvm-project/clang/lib/AST/ExternalASTSource.cpp`
- Purpose: provides default no-op implementations for the `ExternalASTSource` interface.
- Important symbols: default implementations of `CompleteType`, `FindExternalVisibleDeclsByName`, `FindExternalLexicalDecls`, `LoadExternalSpecializations`, `layoutRecordType`, `GetExternalDecl`, and `incrementGeneration`.
- Dependencies: ties into `ASTContext`, `DeclarationName`, `ASTSourceDescriptor`, selector/decl deserialization hooks, and LLVM fatal error handling.
- Integration role: serves as the abstract baseline for real external AST providers; almost every method returns false/null/default so subclasses can override only the capabilities they support.
- Risks: if a subclass forgets to override a capability, behavior silently degrades to “nothing available”; `incrementGeneration` propagates to the top external source and fatally errors on counter overflow.
- Study notes: this file is mainly contract shape, but `incrementGeneration` is the only nontrivial shared mechanism and shows the intended chaining model for layered external sources.
