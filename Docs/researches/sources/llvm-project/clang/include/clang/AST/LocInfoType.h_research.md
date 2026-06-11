# Research: sources/llvm-project/clang/include/clang/AST/LocInfoType.h

Source group: `group-004771-6fc0e21979c9`
Grouped report: `Docs/researches/groups/group-004771-6fc0e21979c9_research.md`

## `sources/llvm-project/clang/include/clang/AST/LocInfoType.h`
- Purpose: defines `LocInfoType`, a transient wrapper that pairs a `QualType` with `TypeSourceInfo*` from parsing.
- Important symbols: custom `TypeClass` value `LocInfo = Type::TypeLast + 1`; `DeclInfo` stores source info; `getType()` returns the wrapped canonical type; `getAsStringInternal` customizes printing.
- Dependencies/configuration: depends only on `Type.h`; construction is private and `Sema` is friended, reinforcing that this is parser/Sema plumbing rather than a general semantic type.
- Integration role: preserves parsed source-location/type-spelling information while shuttling types between Parser and Sema before they settle into normal type-system entities.
- Risks: it explicitly “will not participate in the type system semantics”; treating it like a real semantic type would be wrong. The custom `TypeClass` extends the normal enum range and relies on fitting in `Type`’s encoding.
- Study notes: think of this as an ephemeral carrier for `TypeSourceInfo`, not a user-visible type node.
