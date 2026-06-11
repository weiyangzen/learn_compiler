# Research: sources/llvm-project/clang/lib/CodeGen/CodeGenTypes.cpp

Source group: `group-004889-868484fc6cf3`
Grouped report: `Docs/researches/groups/group-004889-868484fc6cf3_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CodeGenTypes.cpp`
- Purpose: implements AST-to-LLVM type lowering, record layout completion, zero-initializability checks, and type-convertibility checks for function signatures and ABI lowering.
- Important symbols/configuration: `ConvertType`, `ConvertTypeForMem`, and `convertTypeForLoadStore` are the core lowering APIs; `typeRequiresSplitIntoByteArray` handles ABI/storage-size mismatches, especially `_BitInt`; `ConvertFunctionTypeInternal` mediates incomplete-type recursion; `ConvertRecordDeclType` and `getCGRecordLayout` drive record layout caching; `UpdateCompletedType`/`RefreshTypeCacheForClass` invalidate caches on later semantic completion. Device-/language-specific branches exist for CUDA, OpenCL, HLSL, SVE/RVV/Wasm/AMDGPU builtins, matrices, ObjC, member pointers, atomics, and block pointers.
- Dependencies: pulls in ABI/runtime/layout helpers (`CGCXXABI`, `CGCall`, `CGRecordLayout`, `CGOpenCLRuntime`, `CGHLSLRuntime`), AST type/decl/layout APIs, LLVM type/data-layout/module APIs, and `CodeGenModule` for target/runtime services.
- Integration role: this is the main lowering engine behind `CodeGenModule::getTypes()`. It feeds function signatures, global types, record bodies, and memory representation choices used throughout IR generation and ABI classification.
- Risks: many target- and language-specific special cases can affect ABI compatibility. Placeholder/opaque types are used when definitions are incomplete or recursive; cache invalidation (`SkippedLayout`, `TypeCache.clear()`) is intentionally broad and may hide subtle dependencies. Incorrect memory-vs-scalar lowering for bool/bit-int/matrix/atomic types would cause layout or load/store mismatches.
- Study notes: start with `ConvertType`’s big `switch`, then compare with `ConvertTypeForMem` and `convertTypeForLoadStore` to understand the distinction between semantic value type, in-memory type, and load/store type. Record completion and function-type convertibility are the other major themes.
