# Research: sources/llvm-project/clang/lib/Sema/TypeLocBuilder.h

Source group: `group-004985-3a63c5ede6f5`
Grouped report: `Docs/researches/groups/group-004985-3a63c5ede6f5_research.md`

## `sources/llvm-project/clang/lib/Sema/TypeLocBuilder.h`
Purpose: declaration of `TypeLocBuilder`, a non-copyable helper that accumulates `TypeLoc` data in temporary storage and materializes it into AST-owned memory.

Important symbols/configuration:
- Storage model: `Buffer`, `Capacity`, `Index`, inline small-buffer `InlineBuffer`, and alignment bookkeeping `NumBytesAtAlign4` / `AtAlign8`.
- `InlineCapacity = 8 * sizeof(SourceLocation)`: small-buffer optimization sized for common short type-location chains.
- `BufferMaxAlignment = alignof(void *)`: hard upper bound assumed by the implementation.
- Public API:
  - `reserve`, `clear`, `TypeWasModifiedSafely`
  - `pushFullCopy`, `pushTrivial`, `pushTypeSpec`, templated `push<TyLocType>`
  - `getTypeSourceInfo`, `getTypeLocInContext`
- Private helpers: `pushImpl`, `grow`, `getTemporaryTypeLoc`.

Dependencies:
- Includes `clang/AST/ASTContext.h` and `clang/AST/TypeLoc.h`.
- Exposes `TypeSpecTypeLoc`, `TypeSourceInfo`, `QualType`, `SourceLocation`, so it is tightly coupled to Clang AST internals.

Integration role:
- Provides the reusable abstraction Sema code uses when constructing location-aware types incrementally.
- Converts transient builder storage into ASTContext-owned allocations via `CreateTypeSourceInfo` or `Allocate`.

Risks:
- Temporary `TypeLoc` values returned by `push` / `getTemporaryTypeLoc` are invalidated by later pushes; misuse would be easy for future callers.
- Assumes all relevant local alignments fit within pointer alignment and current 4/8-byte special casing in the `.cpp`.
- `reserve` grows exactly to request, while `pushImpl` doubles capacity; mixed policies may matter for allocation behavior.

Study notes:
- The debug contract around `LastTy` explains the required push order: callers build from inner type outward.
- `clear()` resets state but does not release heap capacity; this is optimized for reuse, not shrinking.
