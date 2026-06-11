# Research: sources/llvm-project/clang/utils/TableGen/HLSLEmitter.cpp

Source group: `group-006134-d9ffc48234a8`
Grouped report: `Docs/researches/groups/group-006134-d9ffc48234a8_research.md`

## `sources/llvm-project/clang/utils/TableGen/HLSLEmitter.cpp`
- Purpose: Generates HLSL intrinsic overload declarations/definitions for two outputs: alias wrappers to builtins and inline/detail-based overloads.
- Important symbols: Type helpers `getVectorTypeName()`, `getMatrixTypeName()`, `getFixedTypeName()`, `getElementTypeRecord()`. `TypeInfo` classifies argument/return variability (`TK_Varying`, `TK_ElemType`, `TK_VaryingShape`, `TK_FixedType`, `TK_Void`). `OverloadContext` holds resolved per-intrinsic emission state. `buildOverloadContext()`, `buildWorklist()`, `emitWorklistOverloads()`, and `emitBuiltinOverloads()` drive shape/type expansion and availability/ifdef logic. Public entrypoints are `EmitHLSLAliasIntrinsics` and `EmitHLSLInlineIntrinsics`.
- Dependencies/configuration: Consumes `HLSLBuiltin`, `HLSLType`, `VectorType`, `VaryingShape`, and shader-model availability records. Generated code relies on macros like `_HLSL_BUILTIN_ALIAS`, `_HLSL_AVAILABILITY`, `_HLSL_16BIT_AVAILABILITY`, and `__HLSL_ENABLE_16_BIT`.
- Integration role: This backend turns declarative HLSL intrinsic signatures into the overload surface exposed to users, including availability annotations, vector/matrix/scalar expansion, and forwarding either to builtins or `__detail` helpers.
- Risks: Availability logic for regular, conditional-16-bit, and hard-16-bit types is subtle and easy to regress. Duplicate overload detection is absent, so bad TableGen inputs could emit conflicting declarations. The worklist assumes fixed-type-only intrinsics never require varying-type substitution. Ordering is intentionally canonicalized by `getTypeSortPriority`, so adding new element types requires updating that ranking.
- Study notes: The best reading path is `buildOverloadContext()` -> `buildWorklist()` -> `emitWorklistOverloads()`. That shows how one declarative intrinsic fans out over element types, shapes, guards, and forwarding styles.
