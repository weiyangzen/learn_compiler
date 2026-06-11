# Research: sources/llvm-project/clang/lib/CodeGen/CGOpenMPRuntime.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/CodeGen/CGOpenMPRuntime.cpp`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/CodeGen/CGOpenMPRuntime.cpp/chunk-d3d0f8bdd30f-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/clang/lib/CodeGen/CGOpenMPRuntime.cpp/chunk-d3d0f8bdd30f-00002-of-00003_research.md` |
| 3 | 524288-575765 | `Docs/researches/chunks/sources/llvm-project/clang/lib/CodeGen/CGOpenMPRuntime.cpp/chunk-d3d0f8bdd30f-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d3d0f8bdd30f-00001-of-00003`

## `sources/llvm-project/clang/lib/CodeGen/CGOpenMPRuntime.cpp`

Partial view of Clang’s OpenMP runtime code generation implementation. This chunk covers runtime-region modeling, outlined/inlined OpenMP region emission, source-location and thread-id handling, threadprivate support, target/offload entry registration, worksharing/runtime scheduling calls, task/taskloop allocation, dependency/depobj lowering, affinity lowering, reductions, and task reductions.

**Purpose**

This file bridges Clang AST/OpenMP constructs to LLVM IR calls and helper functions for the OpenMP runtime, mostly through `CGOpenMPRuntime` and `llvm::OpenMPIRBuilder`. It emits outlined functions, runtime calls such as `__kmpc_fork_call`, `__kmpc_barrier`, `__kmpc_omp_task_alloc`, reduction helper functions, dependency arrays, task metadata records, and offload metadata.

**Important Symbols And Structures**

- `CGOpenMPRegionInfo` and derived classes model OpenMP captured regions:
  - `CGOpenMPOutlinedRegionInfo` for parallel-like outlined regions.
  - `CGOpenMPTaskOutlinedRegionInfo` for task outlined functions, including untied-task state switching.
  - `CGOpenMPInlinedRegionInfo` for constructs emitted inline.
  - `CGOpenMPTargetRegionInfo` for target regions.
  - `CGOpenMPInnerExprInfo` for expression evaluation inside an OpenMP context.
- `RegionCodeGenTy::operator()` wraps region callbacks with cleanup scope and optional pre/post actions.
- Runtime ABI enums mirror OpenMP runtime constants:
  - `OpenMPLocationFlags`
  - `IdentFieldIndex`
  - `OpenMPSchedType`
  - `KmpTaskTFields`
- `ReductionCodeGen` handles shared/original/private reduction addresses, aggregate initialization, VLA/array-section sizing, cleanup, and user-defined reduction initializers.
- `CommonActionTy` is a generic pre/post runtime-call wrapper used for critical, master, masked, single, ordered, taskgroup, and task-if0 regions.
- Task helpers create implicit record layouts:
  - `.kmp_privates.t`
  - `kmp_task_t`
  - `kmp_task_t_with_privates`
  - `kmp_task_affinity_info_t`
  - `kmp_depend_info`
  - `kmp_taskred_input_t`

**Runtime And Builder Integration**

`CGOpenMPRuntime::CGOpenMPRuntime` initializes `OMPBuilder` with target/device flags, mandatory offload, unified shared memory, default address space, and runtime calling convention. The implementation mixes direct `__kmpc_*` calls with `OpenMPIRBuilder` paths when `LangOpts.OpenMPIRBuilder` is enabled.

Key runtime calls visible here include:

- Thread/location: `__kmpc_global_thread_num`
- Parallel: `__kmpc_fork_call`, `__kmpc_serialized_parallel`, `__kmpc_end_serialized_parallel`
- Synchronization: `__kmpc_barrier`, `__kmpc_cancel_barrier`, `__kmpc_flush`
- Regions: `__kmpc_critical`, `__kmpc_critical_with_hint`, `__kmpc_master`, `__kmpc_single`, `__kmpc_masked`, `__kmpc_ordered`
- Worksharing loops: `__kmpc_for_static_init*`, `__kmpc_for_static_fini`, dispatch init/next/fini helpers
- Tasks: `__kmpc_omp_task_alloc`, `__kmpc_omp_target_task_alloc`, `__kmpc_omp_task`, `__kmpc_omp_task_with_deps`, `__kmpc_taskloop`, `__kmpc_taskloop_5`
- Threadprivate: `__kmpc_threadprivate_cached`, `__kmpc_threadprivate_register`
- Dependencies/depobj: `__kmpc_alloc`, `__kmpc_free`, `__kmpc_omp_taskwait_deps_51`
- Reductions: `__kmpc_reduce`, `__kmpc_reduce_nowait`, `__kmpc_end_reduce`, `__kmpc_taskred_init`, `__kmpc_taskred_modifier_init`

**Notable Codegen Behavior**

- Thread IDs are cached per function in `OpenMPLocThreadIDMap`, with a synthetic service insertion point when a runtime call must be inserted near allocas.
- `emitUpdateLocation` builds `ident_t` metadata using source filename, function name, line, column, flags, and debug path remapping.
- Parallel outlined functions use `GenerateOpenMPCapturedStmtFunction`; task outlined functions use `GenerateCapturedStmtFunction`.
- Untied tasks are split into numbered parts via a switch on `part_id`; `emitTaskyieldCall` may emit the next untied switch point.
- Target/offload support registers declare-target variables, indirect declare-target functions, vtables for dynamic classes in mapped data, and final offload metadata.
- Task allocation constructs ABI-compatible `kmp_task_t` records and emits proxy entry functions, private mapping functions, destructor callbacks, and task duplication callbacks.
- Dependency lowering supports normal dependencies, iterator-expanded dependencies, `omp_all_memory` via null expressions, and `depobj` by copying stored `kmp_depend_info` arrays.
- Reduction lowering supports simple reductions, runtime reductions, atomic fallback, array-section aggregate reductions, VLA size side channels via artificial threadprivate globals, task reductions, and user-defined reductions.

**Visible Repository-Specific Concern**

This chunk contains a nonstandard-looking `emitPrivateReduction` path and filtering logic in `emitReduction` using `Options.IsPrivateVarReduction`. It creates an internal shared global reduction variable, synchronizes with barriers, performs critical-section combination, broadcasts the final result, then performs another combiner with the original list item.

Potential risks in this visible code:

- `getName({"internal_pivate_", ReductionVarNameStr})` appears to contain a typo: `pivate`.
- `emitPrivateReduction` creates a `GlobalVariable` for reduction state, which may be unsafe or semantically wrong for recursive functions, multiple concurrent teams, nested parallelism, multiple target contexts, or multiple active invocations.
- The sequence uses several barriers and critical regions, which may be expensive and may not match normal OpenMP reduction semantics in all contexts.
- The function emits a final “Combiner with original list item” after broadcasting, which needs careful semantic validation because it may double-combine depending on how `Privates`, `LHSExprs`, and `RHSExprs` are intended.
- `CommonActionTy` can be constructed with null enter callee in reduction paths; its `Enter` method unconditionally calls `EmitRuntimeCall(EnterCallee, ...)`, but these uses appear to rely on only `Exit` being invoked by cleanup. That coupling is subtle.

**Dependencies**

This code depends heavily on Clang CodeGen internals:

- `CodeGenFunction`, `CodeGenModule`, `CGBuilderTy`, `Address`, `LValue`, `RValue`
- AST nodes and OpenMP AST classes: `OMPExecutableDirective`, `OMPTaskDataTy`, `OMPDeclareReductionDecl`, clauses, captured statements, expressions
- LLVM IR APIs: `llvm::Function`, `GlobalVariable`, `BasicBlock`, `SwitchInst`, `PHINode`, `OpenMPIRBuilder`
- OpenMP runtime ABI constants and runtime function IDs from `llvm::omp`

**Study Notes**

- Start with region modeling classes at the top; most later functions assume `CGF.CapturedStmtInfo` carries OpenMP-specific context.
- Follow `emitParallelCall`, `emitTaskCall`, and `emitReduction` as primary examples of how AST-level OpenMP constructs become runtime ABI calls.
- Pay close attention to generated record layouts; field order is ABI-relevant and matches runtime expectations.
- For correctness work, inspect cleanup behavior around `RegionCodeGenTy`, `CommonActionTy`, and `RunCleanupsScope`.
- For reduction work, study both regular runtime reduction and task reduction paths before modifying `emitPrivateReduction`, because they use different helper-function ABIs and initialization/finalization rules.

### Chunk 2: `chunk-d3d0f8bdd30f-00002-of-00003`

## `sources/llvm-project/clang/lib/CodeGen/CGOpenMPRuntime.cpp`

This chunk implements a large part of Clang OpenMP code generation around task waits/cancellation, target outlining and launching, offload mapping metadata, user-defined mappers, target data regions, declare-target emission, teams clauses, and early `declare simd` vector ABI support.

**Purpose and Integration Role**

The code bridges Clang AST OpenMP directives/clauses to LLVM IR and OpenMP runtime ABI calls. It emits calls such as `__kmpc_omp_taskwait`, `__kmpc_omp_taskwait_deps_51`, `__kmpc_cancel`, `__kmpc_fork_teams`, `__kmpc_push_num_teams`, `__tgt_target_data_*_mapper`, and OpenMPIRBuilder-generated target/kernel/data-region constructs. It also constructs the runtime arrays used by target offloading: base pointers, device pointers, sizes, map flags, mappers, names, and non-contiguous descriptors.

**Important Symbols and Configuration**

- `emitTaskwaitCall`, `emitCancellationPointCall`, `emitCancelCall`: lower task synchronization/cancellation to runtime calls and branch/control-flow exits.
- `emitTargetOutlinedFunction` / `emitTargetOutlinedFunctionHelper`: create target outlined functions, handle `uses_allocators`, target attributes, launch bounds, AMDGPU attributes, and vtable registration.
- `computeMinAndMaxThreadsAndTeams`, `getNumTeamsExprForTargetDirective`, `getNumThreadsExprForTargetDirective`: derive launch bounds from OpenMP clauses and `ompx_attribute` attrs.
- `MappableExprsHandler`: central mapper for OpenMP mappable expressions. It computes mapping entries, attach entries, struct/member combined entries, lambda captures, device pointer/address returns, non-contiguous array section metadata, and user-defined mapper integration.
- `MapCombinedInfoTy`: extends `llvm::OpenMPIRBuilder::MapInfosTy` with expression debug info, mapper declarations, and device pointer declarations.
- `emitOffloadingArraysAndArgs`: delegates array allocation/population to `OpenMPIRBuilder`.
- `emitUserDefinedMapper`, `getOrCreateUserDefinedMapperFunc`: generate mapper functions and recursive mapper calls.
- `emitTargetCall`, `emitTargetCallKernelLaunch`, `emitTargetCallFallback`: orchestrate target launch, host fallback, `if`, `device`, `nowait`, `depend`, dynamic group memory, bare target, and task-based target handling.
- `emitTargetDataCalls`, `emitTargetDataStandAloneCall`: generate target data regions and standalone enter/exit/update calls.
- `emitTargetFunctions`, `emitTargetGlobalVariable`, `registerTargetGlobalVariable`, `emitDeferredTargetDecls`: decide host/device emission for declare-target functions/globals.
- `processRequiresDirective`: records `unified_shared_memory` and default atomic ordering.
- `emitDeclareSimdFunction` plus AArch64 helpers: begins vector-function ABI metadata/mangling support for `declare simd`.

**Dependencies**

This code depends heavily on Clang AST OpenMP classes (`OMPExecutableDirective`, clauses, `CapturedStmt`, mapper declarations), Clang CodeGen (`CodeGenFunction`, `CodeGenModule`, `Address`, `LValue`, cleanup scopes), LLVM IR primitives, `llvm::OpenMPIRBuilder`, OpenMP runtime function IDs, target-specific attribute handlers, and Clang diagnostics/debug info.

**Risks and Sharp Edges**

- Mapping logic is highly stateful. Correctness depends on synchronized sizes/order across `BasePointers`, `Pointers`, `Sizes`, `Types`, `Mappers`, `DevicePtrDecls`, and `NonContigInfo`.
- Attach-pointer ordering relies on `AttachPtrComputationOrderMap.at(...)`; callers must have populated attach info for all compared expressions.
- Semantic comparison in `AttachPtrExprComparator` is intentionally limited; comments note missing equivalences such as `p[10]` vs `*(p + 10)`.
- Non-contiguous array-section handling is complex and appears sensitive to pointer-backed sections, dynamic dimensions, and inferred element sizes.
- `emitCombinedEntry` mutates existing map flags, especially `MEMBER_OF`, `TARGET_PARAM`, `PRESENT`, and `OMPX_HOLD`; ordering bugs would affect runtime ABI behavior.
- Several code paths use `llvm_unreachable` for unsupported directive kinds or allocator cases, so frontend validation must prevent invalid combinations.
- Host fallback for reverse offloading is explicitly marked incorrect with respect to `OMP_TARGET_OFFLOAD`.

**Study Notes**

Read `MappableExprsHandler` as the core of OpenMP target data ABI lowering. The long comment in `generateInfoForComponentList` is the best local guide to how source expressions become runtime map entries. The key conceptual split is: captured variables are handled first, unmapped clause-only items later, then arrays are emitted for runtime consumption. For target execution, `emitTargetCall` builds captured vars, mapping arrays, launch dimensions, device ID, and finally delegates launch emission to `OpenMPIRBuilder.emitKernelLaunch`.

### Chunk 3: `chunk-d3d0f8bdd30f-00003-of-00003`

## `sources/llvm-project/clang/lib/CodeGen/CGOpenMPRuntime.cpp`

This chunk implements late-stage Clang code generation support for several OpenMP runtime features: `declare simd` metadata emission, `doacross` ordered dependencies, OpenMP allocator-backed local variables, nontemporal tracking, `lastprivate(conditional:)`, and SIMD-only runtime restrictions.

Important symbols and behavior:

- `emitDoacrossInit` builds an implicit `struct kmp_dim { i64 lo; i64 up; i64 st; }`, creates a stack array of dimensions, fills upper bounds and stride, then calls `__kmpc_doacross_init`. It pushes `DoacrossCleanupTy` so `__kmpc_doacross_fini` runs on normal and EH cleanup paths.
- `EmitDoacrossOrdered<T>` emits counter arrays for `depend(source/sink)` or `doacross(source/sink)` clauses and dispatches to `__kmpc_doacross_post` or `__kmpc_doacross_wait`.
- `emitCall` / `emitOutlinedFunctionCall` centralize runtime/outlined calls and use `EmitNounwindRuntimeCall` when the callee function is marked `doesNotThrow`.
- `getAllocatorVal`, `getAlignmentValue`, and `getAddressOfLocalVariable` implement allocation for variables with `OMPAllocateDeclAttr`, including aligned allocation, size rounding, untied-task address handling, and cleanup through `__kmpc_free`.
- `NontemporalDeclsRAII` tracks variables named in `nontemporal` clauses by pushing/popping a runtime stack of `ValueDecl`s.
- `UntiedTaskLocalDeclsRAII` maps the current LLVM function to stored local-variable addresses for untied task codegen.
- `LastprivateConditionalRAII` manages OpenMP 5.0 `lastprivate(conditional:)` analysis state, including disabling inner analysis for variables captured/private/reduced/linearized in nested target/task/private contexts.
- `emitLastprivateConditionalInit`, `checkAndEmitLastprivateConditional`, `checkAndEmitSharedLastprivateConditional`, and `emitLastprivateConditionalFinalUpdate` implement conditional lastprivate storage, update arbitration, fired-state tracking, and final copy-back.
- `CGOpenMPSIMDRuntime` overrides many full OpenMP runtime entry points with `llvm_unreachable("Not supported in SIMD-only mode")`; only simple reduction forwarding and `emitTargetGlobal` returning `false` are visible exceptions.

Dependencies and integration role:

- Heavily depends on Clang CodeGen infrastructure: `CodeGenFunction`, `CodeGenModule`, `ASTContext`, `LValue`, `Address`, `EHScopeStack`, `CapturedStmt`, and clause AST nodes.
- Uses LLVM IR APIs and OpenMP lowering support: `llvm::OpenMPIRBuilder`, `llvm::FunctionCallee`, `llvm::GlobalVariable`, `llvm::APSInt`, `llvm::omp::RuntimeFunction`.
- Integrates Clang AST OpenMP clauses with runtime ABI calls such as `__kmpc_doacross_init`, `__kmpc_doacross_fini`, `__kmpc_doacross_post`, `__kmpc_doacross_wait`, `__kmpc_alloc`, `__kmpc_aligned_alloc`, and `__kmpc_free`.
- The `declare simd` portion emits architecture-specific variants for x86 and AArch64, including SVE/NEON validation and vector-function signature data.

Risks and notable edge cases:

- Many paths rely on assertions for invariants such as parameter lookup, known lastprivate registrations, source/sink clause kind, and scalar-only handling.
- `emitLastprivateConditionalUpdate` explicitly rejects aggregate lastprivate conditional values via `llvm_unreachable`.
- Pointer/reference linear stride scaling depends on correct pointee/reference type sizing.
- SIMD-only mode is intentionally narrow; accidentally routing unsupported OpenMP constructs into `CGOpenMPSIMDRuntime` will hard-fail.
- The inner parallel-region lastprivate conditional path uses structural pointer casts and unordered volatile atomic stores to a fired flag, which is ABI/layout-sensitive.

Study notes:

- This code is a useful map of how OpenMP semantic clauses become runtime ABI calls and temporary IR data structures.
- RAII classes here are important because OpenMP codegen state is stack-scoped: nontemporal sets, untied-task locals, and lastprivate conditional metadata must be restored precisely.
- `lastprivate(conditional:)` is implemented with per-variable hidden storage plus a global “last observed iteration/value” pair guarded by a critical region unless compiling in OpenMP SIMD-only mode.
- `CGOpenMPSIMDRuntime` documents the boundary between `-fopenmp-simd` support and full OpenMP runtime support by making unsupported operations explicit unreachable paths.
