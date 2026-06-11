# Research: sources/llvm-project/clang/include/clang/AST/ASTUnresolvedSet.h

Source group: `group-004763-300ff5a1ead8`
Grouped report: `Docs/researches/groups/group-004763-300ff5a1ead8_research.md`

## `sources/llvm-project/clang/include/clang/AST/ASTUnresolvedSet.h`
Purpose: ASTContext-allocated unresolved declaration sets, including a lazy external-loading wrapper. `ASTUnresolvedSet` stores `DeclAccessPair`s in `ASTVector`, while `LazyASTUnresolvedSet` defers materialization via a tag bit and `getFromExternalSource`. Integration role: used where overload or unresolved lookup results must live in AST arena memory rather than transient containers. Risks/study notes: `erase` is unordered (swap-with-last), `replace` only updates the first matching declaration, and lazy state is encoded with the underlying vector’s tag bit, so this container depends on `ASTVector` internals.
