# Research: sources/llvm-project/clang/lib/CodeGen/CGOpenMPRuntimeGPU.h

Source group: `group-004884-34c97c44439b`
Grouped report: `Docs/researches/groups/group-004884-34c97c44439b_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGOpenMPRuntimeGPU.h`
- Purpose: declaration of the GPU-specific OpenMP runtime subclass, specializing generic OpenMP lowering for NVPTX/AMDGCN-style target devices.
- Important symbols:
  - Enums `ExecutionMode` (`EM_SPMD`, `EM_NonSPMD`, `EM_Unknown`) and `DataSharingMode` (`DS_CUDA`, `DS_Generic`) define the two major policy axes for device lowering.
  - Private helpers: `emitNonSPMDKernel`, `emitSPMDKernel`, `emitKernelInit`, `emitKernelDeinit`, `emitGenericVarsProlog`, `emitGenericVarsEpilog`, `syncCTAThreads`, `createParallelDataSharingWrapper`.
  - State holders:
    - `WrapperFunctionsMap` maps outlined parallel functions to sharing wrappers.
    - `FunctionGlobalizedDecls` stores remapped locals/escaped params/VLA allocations per function.
    - `TeamsReductions` and `TeamAndReductions` coordinate non-SPMD team reduction buffering/globalization.
    - `IsInTTDRegion`, `CurrentExecutionMode`, `CurrentDataSharingMode` drive contextual lowering decisions.
  - `MappedVarData` / `FunctionData` define the per-function bookkeeping schema for generic data-sharing remaps.
- Dependencies visible here:
  - Inherits from `CGOpenMPRuntime`; directly depends on `CodeGenFunction` and OpenMP statement declarations.
  - Exposes target-device overrides for many base hooks: thread counts, barriers, reductions, teams/parallel calls, parameter translation, function prolog, schedule defaults, lambda capture adjustments, and allocator-address-space handling.
- Integration role:
  - This header is the specialization boundary between generic OpenMP codegen and GPU implementation. It advertises which generic hooks are materially different on GPU targets and what extra state is needed to make that work.
  - It also documents policy choices: device `num_teams` is grid-config driven, `proc_bind` is ignored, and generic data sharing may require local-variable globalization.
- Risks / sharp edges:
  - The class carries significant mutable per-function/per-region state; nested target/teams/parallel lowering must preserve invariants.
  - `getAddressOfLocalVariable` and VLA/globalization paths mean normal local-variable assumptions do not hold on GPUs in generic mode.
- Study notes:
  - Use this file as a map for `CGOpenMPRuntimeGPU.cpp`: every major behavior in the `.cpp` corresponds to one of these overrides or private helpers.
  - The comments around `DataSharingMode` and wrapper/globalization structures explain the conceptual reason the `.cpp` has so much remapping logic.
