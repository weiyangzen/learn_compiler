# Research: sources/llvm-project/clang/lib/CodeGen/CGOpenMPRuntimeGPU.cpp

Source group: `group-004884-34c97c44439b`
Grouped report: `Docs/researches/groups/group-004884-34c97c44439b_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGOpenMPRuntimeGPU.cpp`
- Purpose: GPU-specialized implementation of the OpenMP runtime lowering layer for target devices, covering execution mode selection, GPU reductions, data-sharing/globalization, and device-specific runtime calls.
- Important symbols and flows:
  - `NVPTXActionTy`: `PrePostActionTy` subclass that wraps runtime enter/exit calls and optionally branches around conditional regions.
  - `ExecutionRuntimeModesRAII`: temporarily switches `CGOpenMPRuntimeGPU::ExecutionMode` during kernel emission.
  - `CheckVarsEscapingDeclContext`: AST visitor that finds locals/parameters whose storage must be globalized for generic GPU data sharing; tracks escaped VLAs and delayed VLA cases.
  - `supportsSPMDExecutionMode` / `hasNestedSPMDDirective`: directive-kind analysis that selects SPMD vs generic/non-SPMD kernel lowering.
  - `emitSPMDKernel` / `emitNonSPMDKernel`: top-level target kernel emission paths, wiring kernel init/deinit and region hooks.
  - `emitGenericVarsProlog` / `emitGenericVarsEpilog`: allocate/free shared storage via `__kmpc_alloc_shared` / `__kmpc_free_shared`, remap escaped locals, and handle escaped VLAs.
  - `emitReduction`: GPU reduction lowering using `llvm::OpenMPIRBuilder::createReductionsGPU`, with Clang-generated per-item combiner callbacks.
  - `createParallelDataSharingWrapper`: builds a wrapper around outlined parallel regions so worker threads receive shared arguments from the runtime-side shared-variable list.
- Dependencies visible here:
  - Includes `CGOpenMPRuntimeGPU.h`, `CodeGenFunction.h`, debug info, OpenMP AST nodes/clauses/directives, CUDA target info, and LLVM OpenMP device/grid constants.
  - Relies heavily on base-class hooks from `CGOpenMPRuntime` and on `OMPBuilder` runtime helpers.
- Integration role:
  - Implements the concrete device behavior promised by `CGOpenMPRuntime`: target kernel outlining, parallel/teams calls, reduction codegen, parameter translation for address spaces, function prologs, default schedule selection, and `requires unified_shared_memory` validation.
  - Bridges Clang AST semantics to GPU runtime ABI symbols such as `__kmpc_parallel_60`, `__kmpc_barrier`, `__kmpc_get_shared_variables`, `__kmpc_alloc_shared`, and hardware-thread helper entry points.
- Configuration and policy visible here:
  - Constructor configures `OpenMPIRBuilder` for target-device codegen, default address space, runtime CC, and optional global tuning flags for debug and oversubscription assumptions.
  - `CurrentDataSharingMode` switches to `DS_CUDA` under `OpenMPCUDAMode`; otherwise generic data sharing may globalize escaping locals.
  - `processRequiresDirective` rejects `unified_shared_memory` for older NVIDIA architectures by parsed `OffloadArch`.
- Risks / sharp edges:
  - Escaped-variable globalization is AST-pattern-sensitive; missed cases can silently mis-handle captured references or VLAs.
  - Execution-mode selection is directive-specific and uses `llvm_unreachable` for unexpected kinds; enum drift would be dangerous.
  - GPU reduction correctness depends on builder/runtime algorithm contracts, address-space casts, and per-item combiner generation.
  - Manual address-space rewriting in `translateParameter`, `getParameterAddress`, and outlined-call adaptation is ABI-sensitive.
- Study notes:
  - Read in this order: execution-mode selection, kernel init/deinit, globalization visitor/prolog/epilog, parallel wrapper, then reduction path.
  - The long reduction comment is effectively design documentation for the runtime/compiler split and is central to understanding why helper callbacks and scratchpad paths exist.
