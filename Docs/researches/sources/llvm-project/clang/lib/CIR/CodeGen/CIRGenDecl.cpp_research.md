# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenDecl.cpp

Source group: `group-004859-1d8baf40a45e`
Grouped report: `Docs/researches/groups/group-004859-1d8baf40a45e_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenDecl.cpp`
Purpose: declaration emission for locals/statics, including allocas, initializer strategy, destructor cleanup registration, stack restore for VLAs, and generic `emitDecl` dispatch.

- Important symbols: `emitAutoVarAlloca`, `isTrivialInitializer`, `emitAutoVarInit`, `emitAutoVarCleanups`, `emitVarDecl`, `getOrCreateStaticVarDecl`, `createUnnamedGlobalFrom`, `addInitializerToStaticVarDecl`, `emitStaticVarDecl`, `emitExprAsInit`, `emitAutoVarTypeCleanup`, `emitDestroy`, `emitArrayDestroy`, `pushDestroy*`, `pushIrregularPartialArrayCleanup`.
- Local variable strategy: fixed-size locals become entry-block allocas unless NRVO reuses `returnValue`; VLAs trigger `stacksave` and a normal cleanup via `CallStackRestore`.
- Initializer strategy: trivial default constructors can be skipped; constants may become attributes/stores through `ConstantEmitter`; otherwise explicit expression/aggregate emission is used to preserve CIR-level ctor calls.
- Cleanup helpers defined here: `DestroyObject`, `DestroyNRVOVariableCXX`, `CallStackRestore`, `IrregularPartialArrayDestroy`. These are pushed onto `EHScopeStack` for normal/EH lifetime behavior.
- Static/global handling: `getOrCreateStaticVarDecl` builds `cir::GlobalOp`, applies linkage/TLS/comdat/visibility, and `addInitializerToStaticVarDecl` either installs a constant initializer or routes C++ dynamic init through guarded init.
- Dependencies: `CIRGenCleanup`, `CIRGenConstantEmitter`, AST decl/type queries, CIR global/alloca/store ops, language options like trivial auto var init.
- Integration role: this is the main local/global variable lifetime hub; many higher-level features depend on its ability to allocate storage, initialize it, and register destruction cleanly.
- Risks: extensive NYI coverage for address spaces, byref capture, many constant/global cases, OpenMP/CUDA/debug/sanitizer paths, non-C++ destruction kinds, and some decomposition/VLA cases. Static global rewriting after initializer type mismatch is delicate.
- Study notes: the most useful path is `emitVarDecl -> emitAutoVarAlloca -> emitAutoVarInit -> emitAutoVarCleanups`; it shows CIRGen’s full local-variable lifecycle.
