# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenModule.cpp

Source group: `group-004864-4f471a122538`
Grouped report: `Docs/researches/groups/group-004864-4f471a122538_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenModule.cpp`
Purpose: central per-translation-unit implementation for Clang CIR emission. It owns the MLIR `ModuleOp`, target/language/runtime setup, symbol caches, deferred-emission queues, mangling, linkage/visibility decisions, global/function creation, constant/global materialization, and end-of-module finalization.

Important symbols/configuration:
- `createCXXABI`, `createCUDARuntime`, `createOpenMPRuntime`: select ABI/runtime helpers from `LangOptions` and target ABI kind.
- `CIRGenModule` ctor: seeds cached CIR scalar/pointer types, module attrs (`source language`, `triple`, optimization info, OpenMP offload attrs, CUDA binary handle), and module location/name from the main source file.
- Global/function creation path: `getOrCreateCIRGlobal`, `getAddrOfGlobalVar`, `getOrCreateCIRFunction`, `createCIRFunction`, `getAddrOfFunction`, `emitGlobal*Definition`.
- Deferred/lazy emission: `emitGlobal`, `emitDeferred`, `deferredDecls`, `deferredDeclsToEmit`, `deferredVTables`, `opportunisticVTables`.
- Symbol/type repair: `replaceGlobal`, `replaceUsesOfNonProtoTypeWithRealFunction`, `applyReplacements`.
- Linkage/visibility/TLS: `getCIRLinkageForDeclarator`, `getFunctionLinkage`, `setGlobalVisibility`, `setDSOLocal`, `setTLSMode`, `getDefaultCIRTLSModel`.
- Constant/global helpers: string literal emission, global temporaries, unnamed global constants, template parameter objects, annotations.
- Finalization: `release()` emits deferred work, annotations, used/compiler-used globals, module-level asm, record-layout attrs, AMDGPU/HIP metadata.

Dependencies:
- Clang AST and semantic metadata: `ASTContext`, `Decl` hierarchy, linkage/visibility, `TargetInfo`, `LangOptions`, OpenMP/OpenACC/CUDA attributes.
- CIR/MLIR IR: `cir::GlobalOp`, `cir::FuncOp`, `cir::GlobalViewAttr`, `mlir::ModuleOp`, symbol tables, verifier.
- Internal codegen helpers: `CIRGenFunction`, `CIRGenTypes`, `CIRGenVTables`, `CIRGenCXXABI`, `TargetCIRGenInfo`, `ConstantEmitter`, runtime classes.

Integration role:
- This is the module-level coordinator that all function/type/runtime lowering routes through.
- It converts Clang global declarations into CIR symbol definitions/declarations and attaches target/runtime-specific metadata expected by later CIR lowering passes.
- It bridges AST linkage semantics to CIR linkage/visibility and maintains symbol stability even when type information changes mid-generation.

Risks:
- Many branches are guarded by `errorNYI`/`MissingFeatures` asserts; unsupported paths include multiple ABIs, OpenMP pieces, SYCL, multiversioning, DLL/TLS details, some alias/runtime/global-init cases.
- `replaceGlobal` and no-prototype repair mutate types/usages after initial emission; correctness depends on all user op kinds being covered.
- Symbol cache consistency is critical: functions like `eraseGlobalSymbol`, `replaceGlobal`, `applyReplacements`, and placeholder globals must stay synchronized with MLIR symbol ownership.
- Deferred emission and recursive `emitDeferred()` can be subtle if future code introduces new deferred categories or reentrancy.
- Some target logic currently falls through to x86_64 defaults for unsupported arches/OSes.

Study notes:
- Read constructor, `emitGlobal`, `getOrCreateCIRGlobal`, `getOrCreateCIRFunction`, `emitGlobalVarDefinition`, and `release()` first; they define the lifecycle.
- Then trace linkage/visibility helpers and replacement logic to understand how CIR handles typed pointers and redeclarations.
- Treat `errorNYI` sites as a map of current subsystem boundaries.
