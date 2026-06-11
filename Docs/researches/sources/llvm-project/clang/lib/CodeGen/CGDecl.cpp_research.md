# Research: sources/llvm-project/clang/lib/CodeGen/CGDecl.cpp

Source group: `group-004876-c8f0ff67765c`
Grouped report: `Docs/researches/groups/group-004876-c8f0ff67765c_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGDecl.cpp`
Purpose: implements function-scope declaration codegen for Clang. This file handles local/static variable emission, auto-var allocation and initialization, parameter lowering, cleanup registration, lifetime/fake-use intrinsics, ARC lifetime behavior, VLA handling, and some OpenMP/OpenACC declaration hooks.

Important symbols/configuration:
- Dispatch entry points: `CodeGenFunction::EmitDecl`, `EmitVarDecl`, `EmitAutoVarDecl`, `EmitParmDecl`.
- Static local path: `getStaticDeclName`, `CodeGenModule::getOrCreateStaticVarDecl`, `AddInitializerToStaticVarDecl`, `EmitStaticVarDecl`.
- Auto-var path: `EmitAutoVarAlloca`, `EmitAutoVarInit`, `EmitAutoVarCleanups`, `EmitExprAsInit`.
- Initialization strategy helpers: `emitStoresForConstant`, `emitStoresForZeroInit`, `emitStoresForPatternInit`, `emitStoresForInitAfterBZero`, `constWithPadding`, `replaceUndef`.
- Lifetime/liveness: `EmitLifetimeStart/End`, `EmitFakeUse`, `shouldExtendLifetime`, fake-use cleanup push sites.
- VLA/debug handling: `EmitAndRegisterVariableArrayDimensions`.
- ARC/ObjC handling: `EmitAutoVarWithLifetime`, `tryEmitARCCopyWeakInit`, `EmitNullabilityCheck`, ARC cleanup decisions inside `EmitScalarInit` and `EmitParmDecl`.
- Cleanup machinery in anonymous namespace: `DestroyObject`, `DestroyNRVOVariable*`, `CallStackRestore`, `KmpcAllocFree`, `ExtendGCLifetime`, `CallCleanupFunction`, plus partial-array cleanup classes.

Dependencies:
- CodeGen subsystems: `CGBlocks`, `CGCXXABI`, `CGCleanup`, `CGDebugInfo`, `CGOpenCLRuntime`, `CGOpenMPRuntime`, `CodeGenPGO`, `ConstantEmitter`, `EHScopeStack`.
- AST and semantic info: storage duration, attributes, destruction kinds, OpenMP/OpenACC decl nodes, ObjC lifetimes, trivial-auto-var-init config.
- LLVM IR builders/intrinsics: `GlobalVariable`, `memcpy/memset`, `lifetime_start/end`, `fake_use`, stack save/restore.

Integration role:
- This is the main bridge from local `Decl` AST nodes to concrete stack/global storage and cleanup IR.
- Feeds debug info via `CGDebugInfo` for locals, params, VLAs, and static locals.
- Coordinates with target/runtime layers for OpenCL local vars, OpenMP shared allocations, CUDA shared vars, ARC runtime calls, and sanitizer metadata.

Risks:
- Many behavior gates depend on language/target options (`OpenMP`, `CUDA`, `OpenCL`, ARC, `TrivialAutoVarInit`, reduced debug info); regressions can be mode-specific.
- Cleanup correctness is subtle: NRVO flags, byref forwarding, partial-array destruction, EH-vs-normal cleanup choice, and deferred deactivation all interact.
- Constant-init lowering has multiple heuristics (`bzero`, `memset`, split stores, memcpy from private global); mistakes can affect padding, volatility, code size, or semantics.
- `EmitAutoVarInit` must preserve C/C++ initialization rules while also honoring auto-init hardening; self-reference and capture analysis are approximate and security-relevant.
- OpenMP allocate-address-space rewriting mutates existing globals in place after use replacement, which is fragile.

Study notes:
- The file is easiest to understand as three pipelines: local statics, automatic locals, and parameters.
- Follow `AutoVarEmission` through allocation, init, then cleanup; most feature interactions land there.
- The helper predicates (`isAccessedBy`, `isCapturedBy`, `isTrivialInitializer`) explain many special-case branches.
