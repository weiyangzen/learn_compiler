# Research: sources/llvm-project/clang/include/clang/AST/Type.h

Source group: `group-004775-11775e36ed06`
Grouped report: `Docs/researches/groups/group-004775-11775e36ed06_research.md`

## `sources/llvm-project/clang/include/clang/AST/Type.h`
Purpose: provides inline `Type`/`QualType` helpers that depend on declaration definitions, avoiding a circular dependency with `Decl.h`.

Important symbols/configuration:
- `Type::getAsCXXRecordDecl`, `castAsCXXRecordDecl`, `getAsRecordDecl`, `castAsRecordDecl`, `getAsEnumDecl`, `castAsEnumDecl`, `getAsTagDecl`, `castAsTagDecl`.
- These inspect `CanonicalType`, usually via `dyn_cast<TagType>` / `cast<TagType>`, and return `getDefinitionOrSelf()`.
- `QualType` helpers:
  - `hasNonTrivialToPrimitiveDefaultInitializeCUnion`
  - `hasNonTrivialToPrimitiveDestructCUnion`
  - `hasNonTrivialToPrimitiveCopyCUnion`
  These peel to `getBaseElementTypeUnsafe()->getAsRecordDecl()` and delegate to overloads taking `RecordDecl *`.

Dependencies:
- Includes `Decl.h`, `DeclCXX.h`, and `TypeBase.h`.
- Relies on concrete type nodes such as `TagType`, `RecordType`, `InjectedClassNameType`, `EnumType`.

Integration role:
- Convenience/fast-path API used throughout semantic analysis and codegen when code needs the declaring `Decl` behind a type.
- Returning `getDefinitionOrSelf()` normalizes callers toward complete definitions when available.

Risks:
- `castAs*` variants assume the type kind is correct and will assert/crash if misused.
- Behavior is based on `CanonicalType`, so source sugar is intentionally ignored.
- `getBaseElementTypeUnsafe()` in the `QualType` helpers suggests callers are bypassing some safety checks for efficiency.

Study notes:
- This header is intentionally narrow: only inline methods that require both type and decl knowledge live here.
- The repeated `DefinitionOrSelf` pattern is important for consumers that need consistent access whether or not a complete definition exists yet.
