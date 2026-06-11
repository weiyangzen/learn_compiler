# Research: sources/llvm-project/clang/include/clang/AST/ASTTypeTraits.h

Source group: `group-004763-300ff5a1ead8`
Grouped report: `Docs/researches/groups/group-004763-300ff5a1ead8_research.md`

## `sources/llvm-project/clang/include/clang/AST/ASTTypeTraits.h`
Purpose: runtime type metadata and a tagged storage container for heterogeneous AST nodes (`ASTNodeKind`, `DynTypedNode`, `TraversalKind`). Important mechanics include generated kind enumerators from `.inc` files, pointer-identity vs value-storage distinctions, dense-map hooks, and `BaseConverter` specializations for supported node families. Integration role: this is foundational for AST matchers, generic traversal, node memoization, and APIs that need one container for many AST node types. Risks/study notes: support is intentionally partial; unsupported types can only be queried, not created, and ordering/hash/equality have special-case implementations for `QualType`, `TypeLoc`, and `NestedNameSpecifierLoc` because they lack stable pointer identity.
