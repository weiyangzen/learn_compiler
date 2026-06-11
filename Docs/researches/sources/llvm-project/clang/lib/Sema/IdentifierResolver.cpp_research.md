# Research: sources/llvm-project/clang/lib/Sema/IdentifierResolver.cpp

Source group: `group-004961-08c333253c4a`
Grouped report: `Docs/researches/groups/group-004961-08c333253c4a_research.md`

## `sources/llvm-project/clang/lib/Sema/IdentifierResolver.cpp`
- Purpose: lexical-scope identifier resolution infrastructure mapping `DeclarationName` to visible/shadowed declarations for sema lookup.
- Important symbols: `IdentifierResolver::IdDeclInfoMap` is a pooled allocator for per-name declaration chains; `IdDeclInfo::RemoveDecl` edits a name’s decl vector; `IdentifierResolver::{AddDecl,InsertDeclAfter,RemoveDecl,begin,decls,tryAddTopLevelDecl}` maintain lookup chains stored in `DeclarationName::FETokenInfo`; `isDeclInScope` implements scope-visibility checks with special cases for functions/prototypes/control scopes and HLSL buffers; `compareDeclarations` decides ignore/replace/different for redecls.
- Dependencies/configuration: tied to `Preprocessor`, `ExternalPreprocessorSource`, `IdentifierInfo`, `LangOptions`, `Scope`, and AST decl/redecl context rules. Uses pointer tagging in `FETokenInfo` to distinguish single-decl vs `IdDeclInfo*`.
- Integration role: this is a low-level backbone for Sema name lookup performance. It keeps per-identifier chains current across local scopes, redeclarations, deserialized AST content, and top-level insertion ordering.
- Risks/study notes: correctness depends on careful pointer-tagging discipline and out-of-date identifier synchronization with the external preprocessor source; `tryAddTopLevelDecl` has subtle ordering/replacement rules for imported vs local redeclarations; HLSL buffer decls are intentionally excluded from normal scope conflict checks. Study `FETokenInfo` state transitions and `isDeclInScope` edge cases first.
