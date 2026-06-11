# Research: sources/llvm-project/clang/lib/CodeGen/CGVTables.h

Source group: `group-004886-47824fa7995a`
Grouped report: `Docs/researches/groups/group-004886-47824fa7995a_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGVTables.h`
- Purpose: declares the `CodeGenVTables` service object used by `CodeGenModule`/ABI code to emit and query vtables, VTTs, thunks, and related metadata.
- Important symbols: caches `SubVTTIndices`, `SecondaryVirtualPointerIndices`, `PureVirtualFn`, and `DeletedVirtualFn`; public APIs include `GetAddrOfVTable`, `GetAddrOfVTT`, `EmitVTTDefinition`, `EmitThunks`, `GenerateClassData`, `GenerateConstructionVTable`, `GenerateRelativeVTableAlias`, `RemoveHwasanMetadata`, and `getVTableComponentType`.
- Dependencies: uses AST abstractions like `BaseSubobject`, `GlobalDecl`, `ThunkInfo`, `VTableLayout`, plus LLVM `GlobalVariable`; forward-declares `ConstantArrayBuilder`/`ConstantStructBuilder` used for initializer lowering.
- Integration role: this header defines the stable interface boundary for vtable/VTT emission within Clang CodeGen. It exposes both high-level entry points and the Itanium/Microsoft vtable-context accessors needed by ABI-specific code paths.
- Risks: many APIs assume Itanium vs Microsoft context correctness at call sites; the casts in `getItaniumVTableContext` / `getMicrosoftVTableContext` are unchecked beyond `cast<>`.
- Study notes: use this as the map for the two `.cpp` files. The private helpers reveal the internal pipeline shape: thunk emission, component lowering, relative component lowering, then full initializer/global emission.
