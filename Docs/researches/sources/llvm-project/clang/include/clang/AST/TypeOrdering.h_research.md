# Research: sources/llvm-project/clang/include/clang/AST/TypeOrdering.h

Source group: `group-004776-e6b49aed1020`
Grouped report: `Docs/researches/groups/group-004776-e6b49aed1020_research.md`

## `sources/llvm-project/clang/include/clang/AST/TypeOrdering.h`
Purpose: provides total ordering and dense-map traits for `QualType` and `CanQualType`.

Important symbols/configuration:
- `QualTypeOrdering` orders by `getAsOpaquePtr()` using `std::less<void*>`.
- `llvm::DenseMapInfo<clang::QualType>` and `DenseMapInfo<clang::CanQualType>` define empty/tombstone keys, hashing, and equality via opaque pointers.

Dependencies/integration:
- Depends on `CanonicalType.h` and `Type.h`.
- Enables `QualType` use in ordered containers and LLVM dense hash containers without custom wrapper code.

Risks:
- Ordering/hashing are pointer-identity based, not structural; semantics depend on ASTContext type uniquing.
- Tombstone keys use `reinterpret_cast<clang::Type *>(-1)`, so this is tightly coupled to LLVM dense-map conventions.

Study notes:
- This file is infrastructure for maps/sets, not semantic type comparison logic.
