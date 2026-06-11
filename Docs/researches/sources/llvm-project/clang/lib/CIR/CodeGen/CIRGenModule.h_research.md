# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenModule.h

Source group: `group-004864-4f471a122538`
Grouped report: `Docs/researches/groups/group-004864-4f471a122538_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenModule.h`
Purpose: declaration of the module-level CIR codegen state object. It exposes the orchestration API for symbol creation, deferred emission, runtime helpers, linkage/visibility, global constants, OpenACC/OpenMP hooks, and finalization.

Important symbols/configuration:
- Core ownership fields: `builder`, `astContext`, `langOpts`, `codeGenOpts`, `theModule`, `abi`, `genTypes`, `vtables`, `cudaRuntime`, `openMPRuntime`.
- State/caches: `symbolLookupCache`, `mangledDeclNames`, `manglings`, `replacements`, `constantStringMap`, `materializedGlobalTemporaryMap`, `annotationArgs`, `deferredAnnotations`.
- Deferred work queues: `deferredDecls`, `deferredDeclsToEmit`, `deferredVTables`, `opportunisticVTables`.
- Block-address tracking: `blockAddressInfoToLabel`, `blockAddressToLabel`, `unresolvedBlockAddressToLabel`.
- Public APIs cluster around:
  - symbol/global/function accessors
  - global constant/string/temp creation
  - linkage/visibility/TLS routines
  - OpenACC/OpenMP emission entry points
  - module verification/finalization
  - diagnostics (`errorNYI`, `errorUnsupported`, `error`)

Dependencies:
- CIR builder/type/runtime headers plus Clang AST/Target headers.
- MLIR builtin ops/builders and CIR data layout/enum types.

Integration role:
- Defines the contract used by `CIRGenFunction`, ABI helpers, runtime emitters, and target-specific codegen.
- `CIRGenTypeCache` inheritance exposes common cached CIR type state to all module-level emission.

Risks:
- Header surface is very large; coupling is high between module code, function codegen, ABI lowering, and runtime lowering.
- Many internal mutable maps/vectors are exposed enough that ordering and lifetime assumptions matter.
- The overload set for `getOrCreateCIRFunction`/`getOrCreateCIRGlobal` is subtle; callers must choose correct `ForDefinition_t` and `dontDefer` semantics.

Study notes:
- Use this file as the subsystem index.
- Map fields to lifecycle phases: construction, per-decl emission, deferred fixups, release.
