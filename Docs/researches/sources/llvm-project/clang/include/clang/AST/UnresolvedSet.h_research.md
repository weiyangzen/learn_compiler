# Research: sources/llvm-project/clang/include/clang/AST/UnresolvedSet.h

Source group: `group-004776-e6b49aed1020`
Grouped report: `Docs/researches/groups/group-004776-e6b49aed1020_research.md`

## `sources/llvm-project/clang/include/clang/AST/UnresolvedSet.h`
Purpose: small container abstraction for sets of unresolved declarations, storing `DeclAccessPair` entries used during name lookup / overload-resolution-related AST nodes.

Important symbols/configuration:
- `UnresolvedSetIterator` is a random-access iterator adaptor exposing `getDecl`, `getAccess`, `getPair`, and mutation helpers.
- `UnresolvedSetImpl` provides common operations: `addDecl`, `replace`, `erase`, `truncate`, `append`, `assign`, indexing, and iteration.
- `UnresolvedSet<InlineCapacity>` is a thin subclass with inline `SmallVector` storage.

Dependencies/integration:
- Depends on `DeclAccessPair`, `AccessSpecifier`, `ArrayRef`, `SmallVector`, and LLVM iterator utilities.
- Used by AST nodes such as overload/unresolved lookup expressions; friend declarations mention `OverloadExpr`.

Risks:
- `erase` is swap-with-last, so it does not preserve order.
- `UnresolvedSetImpl` reinterprets `this` as `SmallVectorImpl<DeclAccessPair>`; this layout trick relies on `UnresolvedSet` being the only subclass and having `Decls` as the first/compatible storage target.
- Iterator mutation APIs expose internal storage directly.

Study notes:
- This is a storage façade optimized for AST internals, not a general-purpose stable set abstraction.
