# Research: sources/llvm-project/clang/lib/CodeGen/CGOpenMPRuntime.h

Source group: `group-004884-34c97c44439b`
Grouped report: `Docs/researches/groups/group-004884-34c97c44439b_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGOpenMPRuntime.h`
- Purpose: primary OpenMP codegen interface for Clang CodeGen. It defines the host/runtime abstraction layer used to lower OpenMP directives, outlining, reductions, tasks, target offload, threadprivate handling, loop scheduling, and device-specialized overrides.
- Important symbols:
  - `PrePostActionTy` and `RegionCodeGenTy`: generic wrapper for directive body emission, with optional enter/exit hooks around region codegen.
  - `OMPTaskDataTy`: packed per-task lowering state for private/firstprivate/lastprivate/reduction operands, depend clauses, final/schedule/priority values, and taskloop/task-reduction flags.
  - `ReductionCodeGen`: helper that computes lvalues, sizes, base decls, initialization/cleanup, and declare-reduction integration for reduction items.
  - `CGOpenMPRuntime`: large virtual interface for emitting nearly every OpenMP runtime interaction.
  - RAII helpers such as `DisableAutoDeclareTargetRAII`, `NontemporalDeclsRAII`, `UntiedTaskLocalDeclsRAII`, `LastprivateConditionalRAII` manage codegen-side stacks and mode toggles.
  - `CGOpenMPSIMDRuntime`: specialization that overrides many operations to emit SIMD-only behavior instead of full runtime orchestration.
- Configuration/state carried by `CGOpenMPRuntime`:
  - Owns `llvm::OpenMPIRBuilder OMPBuilder` and numerous caches/maps: debug locations, UDR/UDM functions, lastprivate-conditional metadata, untied task stacks, internal globals, emitted target decl tracking, deferred globals, nontemporal decl stacks.
  - Tracks OpenMP requires/runtime state via `HasRequiresUnifiedSharedMemory`, `RequiresAtomicOrdering`, `HasEmittedTargetRegion`, and `HasEmittedDeclareTargetRegion`.
  - Stores ABI-relevant runtime types (`KmpTaskTQTy`, `KmpDependInfoTy`, `KmpTaskAffinityInfoTy`, `KmpDimTy`, `KmpRoutineEntryPtrTy`, `KmpCriticalNameTy`).
- Dependencies visible here:
  - Clang AST OpenMP nodes (`OMPExecutableDirective`, `OMPLoopDirective`, `OMPDependClause`, `OMPDeclareReductionDecl`, `OMPDeclareMapperDecl`, `OMPRequiresDecl`).
  - Core CodeGen types (`CodeGenFunction`, `CodeGenModule`, `Address`, `LValue`).
  - LLVM OpenMP IR builder/runtime enums and LLVM IR types.
- Integration role:
  - This header is the extension seam between generic OpenMP lowering and target-specific runtimes. GPU/device runtimes override methods such as `emitTargetOutlinedFunction`, `emitParallelCall`, reduction lowering, target data mapping, and address translation.
  - The API couples AST-driven semantic info to runtime ABI calls like `__kmpc_*`, offload entry creation, and outlined helper generation.
- Risks / sharp edges:
  - Very stateful design: multiple per-function stacks/maps must be kept balanced via RAII and `functionFinished`; leaks or mismatched push/pop would miscompile later regions.
  - Many methods depend on subtle directive-kind distinctions and clause combinations; incorrect override selection can change ABI or execution mode.
  - Target/device handling mixes semantic policy, runtime ABI contracts, and IRBuilder use, so refactors risk host/device regressions.
- Study notes:
  - Read this as the contract first, then match implementations in target-specific files like `CGOpenMPRuntimeGPU.cpp`.
  - Pay attention to method families: outlining, loop scheduling, reduction/task reduction, target/offload, threadprivate/declare target, and lastprivate conditional support.
