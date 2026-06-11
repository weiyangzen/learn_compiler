# Research: sources/llvm-project/clang/include/clang/AST/Redeclarable.h

Source group: `group-004774-f7e56e24cdc0`
Grouped report: `Docs/researches/groups/group-004774-f7e56e24cdc0_research.md`

## `sources/llvm-project/clang/include/clang/AST/Redeclarable.h`
- Purpose: shared infrastructure for declarations that participate in redeclaration chains, plus lighter-weight merging support for AST-imported non-redeclarable decls.
- Core design: `Redeclarable<decl_type>` stores a circular chain with two per-node facts: `First` points to the canonical/first decl, and `RedeclLink` encodes either previous decl, latest decl, or an uninitialized-latest state.
- Important symbols:
  - `DeclLink`: tagged wrapper over `llvm::PointerUnion` and `LazyGenerationalUpdatePtr`, with lazy completion via `ExternalASTSource::CompleteRedeclChain`.
  - `getPreviousDecl`, `getFirstDecl`, `getMostRecentDecl`, `setPreviousDecl`, and `redecl_iterator`.
  - `Mergeable<decl_type>`: separate path for module merging via `getPrimaryMergedDecl`.
  - `CanonicalDeclPtr<decl_type>` plus `DenseMapInfo` / `PointerLikeTypeTraits`: canonicalized decl pointer wrapper for maps and pointer-like containers.
- Dependencies: `ExternalASTSource`, `ASTContext`, `Decl`, LLVM pointer/tagging utilities, iterator utilities.
- Integration role: this is a central AST identity mechanism. Serialization, AST merging, incremental parsing, and external AST completion all appear in the visible friend list or link logic.
- Risks/invariants:
  - The chain is intentionally circular; invalid links can cause infinite traversal, guarded only by iterator assertions.
  - `DeclLink` overloads “first” nodes with “latest” storage, so canonical-vs-noncanonical invariants must hold exactly.
  - Low-bit pointer tagging and `reinterpret_cast` of `ASTContext` into `void *` are compact but fragile if layout/alignment assumptions change.
- Study notes: understand the temporal terms “first”, “previous”, and “latest” separately from canonical identity; the header comment is essential to reading the API correctly.
