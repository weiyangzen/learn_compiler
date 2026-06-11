# Research: sources/llvm-project/clang/lib/CodeGen/CGStmtOpenMP.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/CodeGen/CGStmtOpenMP.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/CodeGen/CGStmtOpenMP.cpp/chunk-ff5fc5a4c68f-00001-of-00002_research.md` |
| 2 | 262144-378670 | `Docs/researches/chunks/sources/llvm-project/clang/lib/CodeGen/CGStmtOpenMP.cpp/chunk-ff5fc5a4c68f-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-ff5fc5a4c68f-00001-of-00002`

## `sources/llvm-project/clang/lib/CodeGen/CGStmtOpenMP.cpp`

Purpose: emits LLVM IR for Clang OpenMP executable directives. This chunk covers large parts of statement-level OpenMP lowering: lexical/private scope setup, captured-region outlined functions, parallel/loop/simd/worksharing/sections/single/master/masked/critical/task/taskgroup/flush/depobj/scan handling, and bridge paths to `llvm::OpenMPIRBuilder`.

Important symbols and helpers:
- `getEffectiveDirectiveKind()` remaps `omp loop bind(...)` into effective `for`, `distribute`, or `simd` semantics.
- `OMPLexicalScope`, `OMPParallelScope`, `OMPTeamsScope`, `OMPLoopScope`, `OMPSimdLexicalScope` manage source scopes, pre-init emission, captured variables, and inlined shared/private mappings.
- `GenerateOpenMPCapturedStmtFunction()` and `GenerateOpenMPCapturedStmtFunctionAggregate()` create outlined OpenMP helper functions, including reduced-debug-info wrapper functions and target/device-kernel calling conventions.
- Clause emitters include `EmitOMPFirstprivateClause`, `EmitOMPPrivateClause`, `EmitOMPCopyinClause`, `EmitOMPLastprivateClauseInit/Final`, `EmitOMPReductionClauseInit/Final`, `EmitOMPLinearClause*`, and `EmitOMPPrivateLoopCounters`.
- Loop lowering centers on `EmitOMPInnerLoop`, `EmitOMPOuterLoop`, `EmitOMPWorksharingLoop`, `EmitOMPForOuterLoop`, `EmitOMPDistributeOuterLoop`, `EmitOMPLoopBody`, and SIMD helpers.
- OpenMPIRBuilder integration appears for parallel, canonical loops, simd, unroll, for, sections, section, master, masked, critical, and taskgroup when feature support is sufficient.
- Task support is concentrated in `EmitOMPTaskBasedDirective`, `EmitOMPTargetTaskBasedDirective`, `processInReduction`, `buildDependences`, and task/taskwait/taskgroup emitters.

Dependencies and integration:
- Deeply coupled to Clang AST OpenMP nodes (`OMPExecutableDirective`, `OMPLoopDirective`, clause classes, `CapturedStmt`) and CodeGen internals (`CodeGenFunction`, `CodeGenModule`, `CGOpenMPRuntime`, `ReductionCodeGen`, `OMPPrivateScope`, cleanup scopes).
- Emits runtime calls through `CGM.getOpenMPRuntime()` for barriers, parallel/task calls, reductions, worksharing dispatch/static init, target/task reductions, threadprivate access, allocation, depobj, and flush.
- Uses LLVM IR primitives directly for control flow, pointer/int casts, PHIs, loads/stores, function attributes, debug metadata, and intrinsic calls.
- OpenMPIRBuilder paths coexist with older runtime-specific lowering, with conservative feature checks before delegating.

Configuration-sensitive behavior:
- `LangOpts.OpenMPIRBuilder` selects newer builder lowering for supported constructs.
- `LangOpts.OpenMPSimd`, `OpenMPIsTargetDevice`, `OpenMPUseTLS`, target TLS support, OpenMP version, optimization level, sample profiles, GPU target status, SPIR-V target status, and reduced debug info all affect generated IR.
- SIMD metadata and vectorization behavior depend on `simdlen`, `safelen`, `order(concurrent)`, ordered-simd nesting, and inscan reductions.
- Schedule lowering handles static, dynamic, guided, runtime, auto, ordered, chunking, monotonic/nonmonotonic modifiers, and combined distribute/for bounds.

Risks and sharp edges:
- Many paths depend on exact AST shapes and clause-side generated helper expressions; bad assumptions often assert or hit `llvm_unreachable`.
- Captured variable handling is delicate: by-copy non-pointers may be cast through `uintptr_t`, VLAs require separate size tracking, and aggregate target paths use flat promoted `intptr_t` context arrays.
- Debug wrapper functions reorder IR functions and remap arguments, which is easy to break when changing parameter construction.
- OpenMPIRBuilder support is partial; unsupported clauses intentionally fall back, so feature expansion must preserve semantic parity.
- Lastprivate conditional, inscan reduction, task reduction, and combined distribute/parallel-for paths have complex synchronization/barrier requirements.
- Several comments flag technical debt, especially task reduction fixups and pointer/int conversions.

Study notes:
- Read this file by construct family: scopes/capture lowering first, then clause emitters, then loop lowering, then individual directive emitters.
- For any directive change, trace both the legacy runtime path and the `OpenMPIRBuilder` path if present.
- For loop work, follow the helper variables: iteration variable, last iteration, lower/upper bound, stride, is-last-iter, combined bounds, and dispatch bounds.
- For data-sharing bugs, inspect `OMPPrivateScope` population order and whether `Privatize()` happens before expression emission.
- This chunk ends inside `EmitOMPScanDirective`, so scan lowering is only partially visible here.

### Chunk 2: `chunk-ff5fc5a4c68f-00002-of-00002`

## `sources/llvm-project/clang/lib/CodeGen/CGStmtOpenMP.cpp`

Partial chunk of Clang CodeGen for OpenMP statement/directive emission. This region lowers several OpenMP constructs into LLVM IR and OpenMP runtime/IRBuilder calls, especially `distribute`, `ordered`, `atomic`, target/offload, teams, taskloop, generic loop, and simple executable directives.

**Purpose and Integration Role**

This code sits in `CodeGenFunction` and translates Clang AST OpenMP directives into IR-level control flow, runtime calls, outlined functions, privatization scopes, and target offload entry points. It bridges semantic OpenMP directive objects such as `OMPLoopDirective`, `OMPAtomicDirective`, `OMPTargetDirective`, etc. with `CGOpenMPRuntime` and `llvm::OpenMPIRBuilder`.

**Important Symbols and Behavior**

- `EmitOMPDistributeLoop`: emits distribute loop setup, precondition checks, helper variables, firstprivate/private/reduction/lastprivate handling, static or dynamic distribute scheduling, simd finalization, and runtime finish calls.
- `emitOMPDistributeDirective` / `EmitOMPDistributeDirective`: wrappers that emit distribute as an inlined directive.
- `EmitOMPOrderedDirective`: supports ordered depend/doacross and ordered threads/simd paths. Uses `OpenMPIRBuilder` when enabled; otherwise falls back to runtime callbacks.
- Atomic helpers:
  - `emitOMPAtomicReadExpr`
  - `emitOMPAtomicWriteExpr`
  - `emitOMPAtomicUpdateExpr`
  - `emitOMPAtomicCaptureExpr`
  - `emitOMPAtomicCompareExpr`
  - `EmitOMPAtomicDirective`
- `EmitOMPAtomicSimpleUpdateExpr` tries to use LLVM `atomicrmw` when possible, otherwise falls back to compare-and-swap update logic.
- `emitOMPAtomicCompareExpr` delegates compare/capture/fail-only atomic compare generation to `OpenMPIRBuilder::createAtomicCompare`.
- Target/offload helpers:
  - `emitCommonOMPTargetDirective`
  - `EmitOMPTargetDeviceFunction`
  - `EmitOMPTargetDirective`
  - many `EmitOMPTarget*DeviceFunction` and directive emitters
- Teams helpers:
  - `emitCommonOMPTeamsDirective`
  - `EmitOMPTeamsDirective`
  - combined target/teams/distribute/parallel/simd variants
- Data mapping:
  - `EmitOMPUseDevicePtrClause`
  - `EmitOMPUseDeviceAddrClause`
  - `EmitOMPTargetDataDirective`
  - `EmitOMPTargetEnterDataDirective`
  - `EmitOMPTargetExitDataDirective`
  - `EmitOMPTargetUpdateDirective`
- Taskloop support:
  - `EmitOMPTaskLoopBasedDirective`
  - `EmitOMPTaskLoopDirective`
  - masked/master/parallel taskloop variants
- Generic loop support:
  - `EmitOMPGenericLoopDirective`
  - `EmitOMPParallelGenericLoopDirective`
  - `EmitOMPTeamsGenericLoopDirective`
  - target parallel/teams generic loop variants
- `EmitSimpleOMPExecutableDirective`: fallback/inlined emission for simpler executable directives, with special treatment for scan, simd, tasking firstprivates, loop counters, and lastprivate conditional updates.

**Dependencies**

Visible code depends heavily on:

- Clang AST OpenMP directive and clause types: `OMP*Directive`, `OMP*Clause`, `OMPLoopDirective`, `OMPAtomicDirective`, etc.
- Clang CodeGen infrastructure: `CodeGenFunction`, `CodeGenModule`, `LValue`, `RValue`, `Address`, `LexicalScope`, `OMPLexicalScope`, `OMPPrivateScope`.
- OpenMP runtime abstraction: `CGOpenMPRuntime`.
- LLVM IR primitives: `llvm::Value`, `llvm::Function`, `llvm::BasicBlock`, `llvm::AtomicOrdering`, `llvm::AtomicRMWInst`, `llvm::OpenMPIRBuilder`.
- OpenMP semantic enums: `OpenMPDirectiveKind`, `OpenMPClauseKind`, schedule kinds, bind kinds, interop types.

**Configuration and Feature Switches**

- `CGM.getLangOpts().OpenMPIRBuilder` selects IRBuilder-based ordered/cancel/atomic compare paths in some cases.
- `CGM.getLangOpts().OpenMPIsTargetDevice` controls whether target regions are emitted inline on device.
- `CGM.getLangOpts().OMPTargetTriples.empty()` disables offload/data mapping emission when no targets are configured.
- `CGM.getLangOpts().OpenMPOffloadMandatory` reports mandatory-offload diagnostics if target offload cannot be emitted.
- `CGM.getLangOpts().OpenMP < 51` preserves older OpenMP atomic capture flush behavior.
- `NDEBUG` gates debug-only target teams loop codegen status logging.

**Risks and Subtle Areas**

- Atomic lowering is highly type- and ordering-sensitive. `atomicrmw` is only used for supported scalar/simple lvalues and target-supported atomic widths; otherwise CAS fallback is required.
- Flush placement differs by atomic clause kind and OpenMP version, especially capture behavior before OpenMP 5.1.
- Target offload entry emission depends on constant-folded `if` clauses and available target triples; wrong handling can silently change host/device behavior.
- Device pointer/address privatization in `target data` relies on matching captured declarations, including `OMPCapturedExprDecl` member expressions.
- Combined directives reuse lower-level emitters with different `InnermostKind` values; mislabeling affects runtime calls, cancellation, reductions, and outlining.
- Taskloop code assumes captured parameter positions for lower bound, upper bound, stride, and last-iteration values.
- Generic loop lowering dispatches based on `bind` clause; unknown/unimplemented cases inline the underlying statement, which may not provide full OpenMP semantics.

**Study Notes**

Read this chunk as a dispatcher layer plus many specialized lowering paths. Most directive emitters follow a pattern: establish lexical/private scope, emit clause initialization, call a common runtime/IRBuilder helper, emit body or nested directive, then finalize reductions/lastprivate/linear state. For understanding behavior, track three things for each construct: the AST directive object, the runtime/IRBuilder call it maps to, and the scope/private state active around the generated body.
