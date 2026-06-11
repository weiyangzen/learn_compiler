# Research: sources/llvm-project/clang/lib/Sema/TypeLocBuilder.cpp

Source group: `group-004985-3a63c5ede6f5`
Grouped report: `Docs/researches/groups/group-004985-3a63c5ede6f5_research.md`

## `sources/llvm-project/clang/lib/Sema/TypeLocBuilder.cpp`
Purpose: implementation of `clang::TypeLocBuilder`, which assembles `TypeLoc` storage bottom-up in a raw byte buffer for later emission as `TypeSourceInfo` or contextual `TypeLoc`.

Important symbols/configuration:
- `pushFullCopy(TypeLoc L)`: clones an existing full `TypeLoc` chain by walking outer-to-inner, then pushing inner-to-outer so the builder’s reverse-growing layout stays valid.
- `pushTrivial(ASTContext &, QualType, SourceLocation)`: creates a structurally correct `TypeLoc` tree with every local location initialized to the same `Loc`.
- `grow(size_t)`: reallocates buffer, preserves occupied suffix, and adjusts `Index`.
- `pushImpl(QualType, size_t, unsigned)`: core allocator/alignment routine; enforces debug-time type nesting via `LastTy`, grows capacity, manages 4/8-byte padding, updates `Index`, and returns a temporary `TypeLoc`.

Dependencies:
- Relies on `TypeLoc` APIs such as `getFullDataSize`, `getNextTypeLoc`, `getTypeLocClass`, `getLocalDataSize`, `initializeLocal`, and `getFullDataSizeForType`.
- Uses macro expansion from `clang/AST/TypeLocNodes.def` to cover all concrete `TypeLoc` subclasses without hand-written switches.
- Depends on `ASTContext` only for trivial initialization.

Integration role:
- Sits in Sema’s type-source-info construction path, bridging semantic `QualType` structure and source-location-bearing `TypeLoc` memory layout.
- Produces raw in-memory layouts that must match `TypeLoc` class expectations exactly.

Risks:
- `pushImpl` alignment/padding logic is fragile and explicitly called “a absolute mess”; subtle changes to `TypeLoc` local sizes/alignment can silently break layout.
- Heavy use of `memcpy`/`memmove` means correctness depends on exact opaque-data size/alignment contracts.
- Debug-only `LastTy` checks catch builder misuse, but release builds rely on callers being disciplined.

Study notes:
- The builder grows backward from buffer end; understanding `Index`, `NumBytesAtAlign4`, and `AtAlign8` is key.
- Read this alongside `TypeLoc` storage conventions and `TypeLocNodes.def`; the code is mostly a storage-layout engine, not semantic logic.
