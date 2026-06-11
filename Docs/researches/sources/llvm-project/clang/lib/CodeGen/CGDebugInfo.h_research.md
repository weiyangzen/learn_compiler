# Research: sources/llvm-project/clang/lib/CodeGen/CGDebugInfo.h

Source group: `group-004876-c8f0ff67765c`
Grouped report: `Docs/researches/groups/group-004876-c8f0ff67765c_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGDebugInfo.h`
Purpose: declares `clang::CodeGen::CGDebugInfo`, the central Clang CodeGen-side builder for LLVM debug metadata. It owns compile-unit state, file/type/subprogram caches, current source location state, lexical-scope state, and APIs for emitting variable/function/type/import/call-site metadata into LLVM IR.

Important symbols/configuration:
- Core state: `CodeGenModule &CGM`, `llvm::DIBuilder DBuilder`, `llvm::DICompileUnit *TheCU`, `DebugKind`, `DebugTypeExtRefs`.
- Location/scope tracking: `CurLoc`, `CurLocFile`, `CurLocLine`, `CurLocColumn`, `CurInlinedAt`, `LexicalBlockStack`, `RegionMap`, `FnBeginRegionCount`.
- Type/debug caches: `TypeCache`, `SizeExprCache`, Objective-C caches, `ModuleCache`, `ReplaceMap`, `FwdDeclReplaceMap`, `DIFileCache`, `SPCache`, declaration/namespace/static-member caches.
- VLA/coroutine/key-instruction support: `registerVLASizeExpression`, `CoroutineParameterMappings`, `ParamDbgMappings`, `KeyInstructionsInfo`.
- Major emission APIs: `emitFunctionStart/End`, `EmitFunctionDecl`, `EmitDeclareOfAutoVariable`, `EmitDeclareOfArgVariable`, `EmitGlobalVariable`, `EmitUsing*`, `EmitImportDecl`, `getOrCreate*Type`, `completeType/completeClass`, `CreateTrapFailureMessageFor`, source-atom APIs.
- RAII helpers in this header: `ApplyDebugLocation`, `ApplyInlineDebugLocation`, `SanitizerDebugLocation`.

Dependencies:
- Clang AST/source model: `Decl*`, `Type*`, `SourceLocation`, `ModuleMap`, template args, ObjC/C++ record declarations.
- LLVM debug metadata APIs: `llvm::DIBuilder`, `DIType`, `DISubprogram`, `DILocation`, `DINodeArray`, `TrackingMDRef`.
- CodeGen integration points: `CodeGenModule`, `CodeGenFunction`, `CGBuilderTy`, block/coroutine/sanitizer helpers.

Integration role:
- Sits between Clang AST semantics and LLVM debug metadata emission.
- Provides the per-function hooks used by `CGDecl.cpp` / `CGDeclCXX.cpp` for locals, args, globals, synthetic frames, and debug locations.
- Encapsulates ABI- and language-specific type lowering for debug info without exposing LLVM metadata construction details to the rest of CodeGen.

Risks:
- Highly stateful: wrong `CurLoc` / `CurInlinedAt` / lexical stack balance can misattribute many instructions.
- Cache replacement paths (`ReplaceMap`, forward decl RAUW) imply deferred mutation; ordering bugs can leave incomplete or stale metadata.
- Many specialized type-entry points increase coverage burden across ObjC, C++, OpenCL, HLSL, WebAssembly, AMDGPU.
- Source-atom metadata and synthetic inline frames affect profiling/sanitizer symbolization and are easy to misuse if locations are absent.

Study notes:
- Read this as the public contract for all debug emission in Clang CodeGen.
- The overload set around `CreateType` and `getOrCreate*Type` defines the main type-lowering surface.
- The RAII helpers matter: much of correctness depends on scoped save/restore rather than direct mutation.
