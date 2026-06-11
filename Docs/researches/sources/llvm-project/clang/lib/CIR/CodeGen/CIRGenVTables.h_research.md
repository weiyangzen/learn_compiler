# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenVTables.h

Source group: `group-004866-bed6240ffaef`
Grouped report: `Docs/researches/groups/group-004866-bed6240ffaef_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenVTables.h`
- Purpose: declares the vtable/VTT/thunk emission API used by CIR codegen.
- Important symbols: `CIRGenVTables`, cached `vtContext`, `subVTTIndicies`, `secondaryVirtualPointerIndices`, `pureVirtualFn`, `deletedVirtualFn`, plus APIs such as `createVTableInitializer`, `generateConstructionVTable`, `getAddrOfVTT`, `emitVTTDefinition`, `emitThunks`, `maybeEmitThunk`, `generateClassData`, `isVTableExternal`, `getVTableType`.
- Dependencies: Clang AST types (`GlobalDecl`, `VTableLayout`, `BaseSubobject`, `CXXRecordDecl`), CIR dialect types (`cir::GlobalOp`, `cir::FuncOp`, `cir::RecordType`), MLIR `Type`/`Attribute`.
- Integration role: central façade for all CIR vtable work; `CIRGenModule` owns/uses it and the CXX ABI layer calls into it for concrete emission.
- Risks: the header exposes Itanium-specific helpers directly via `getItaniumVTableContext`, so abstraction is intentionally ABI-skewed. Cache maps are stateful and depend on stable AST identities.
- Study notes: read this before the `.cpp` to map the responsibilities: component emission, construction vtables, VTT indexing, thunk emission, and top-level class-data generation.
