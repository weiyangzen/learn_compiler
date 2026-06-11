# Research: sources/llvm-project/llvm/lib/Frontend/OpenMP/OMPIRBuilder.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Frontend/OpenMP/OMPIRBuilder.cpp`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Frontend/OpenMP/OMPIRBuilder.cpp/chunk-12bd1f691353-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Frontend/OpenMP/OMPIRBuilder.cpp/chunk-12bd1f691353-00002-of-00003_research.md` |
| 3 | 524288-531415 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Frontend/OpenMP/OMPIRBuilder.cpp/chunk-12bd1f691353-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-12bd1f691353-00001-of-00003`

## `sources/llvm-project/llvm/lib/Frontend/OpenMP/OMPIRBuilder.cpp`

This chunk implements a large portion of LLVM’s `OpenMPIRBuilder`, a frontend utility for lowering OpenMP constructs into LLVM IR and OpenMP runtime calls. The visible code covers runtime declaration creation, source-location metadata, outlining, barriers/cancellation, target kernel launch plumbing, host/device parallel lowering, tasks/taskloops/taskgroups, sections, reductions, scans, canonical loop construction, and static workshare loop lowering.

Important configuration and helper state:

- Hidden command-line options:
  - `openmp-ir-builder-optimistic-attributes`
  - `openmp-ir-builder-unroll-threshold-factor`
  - `openmp-ir-builder-use-default-max-threads`
- `OpenMPIRBuilderConfig` stores target/device/GPU flags and OpenMP `requires` flags: reverse offload, unified address, unified shared memory, dynamic allocators.
- `getGridValue` selects GPU grid constants for AMDGPU, NVPTX, and SPIR-V; AMDGPU depends on `+wavefrontsize64`.
- Schedule helpers compute `OMPScheduleType` from OpenMP schedule kind, chunking, SIMD, monotonic/nonmonotonic, ordered, and distribute schedule state.
- CFG helpers `spliceBB`, `splitBB`, `splitBBWithSuffix`, `redirectTo`, and `restoreIPandDebugLoc` are central to building valid IR around incomplete insertion points.

Major symbols and behavior:

- Runtime integration:
  - `getOrCreateRuntimeFunction`, `getOrCreateRuntimeFunctionPtr`, and `createRuntimeFunctionCall` declare/call OpenMP runtime functions from `OMPKinds.def`.
  - Runtime declarations get calling convention from config and optional attributes via `addAttributes`.
  - `__kmpc_fork_call` and `__kmpc_fork_teams` receive LLVM callback metadata.
- Finalization/outlining:
  - `OpenMPIRBuilder::finalize` extracts deferred regions with `CodeExtractor`, forwards target CPU/features, removes artificial extractor entry blocks, runs post-outline callbacks, hoists allocas, emits offload metadata, and may emit `llvm.compiler.used`.
  - `FinalizationInfo` lazily creates/merges finalization blocks.
  - `OMPCodeExtractor`, `DeviceSharedMemCodeExtractor`, and `DeviceSharedMemOutlineInfo` customize outlining, including shared-memory allocation/free for generic target kernels.
- Source locations:
  - `getOrCreateSrcLocStr` and `getOrCreateIdent` build cached `ident_t` globals, with OpenMP runtime “C-mode” flag forced.
  - Debug locations are converted into `;file;function;line;column;;` strings, falling back to `;unknown;unknown;0;0;;`.

OpenMP construct lowering visible in this chunk:

- Barriers and cancellation:
  - `createBarrier` emits `__kmpc_barrier` or `__kmpc_cancel_barrier`, choosing barrier flags based on directive kind.
  - `createCancel`, `createCancellationPoint`, and `emitCancelationCheckImpl` split CFG and route cancellation to the active finalization block.
- Target/offload:
  - `getKernelArgsVector`, `emitTargetKernel`, and `emitKernelLaunch` assemble `KernelArgs`, call `__tgt_target_kernel`, and branch to fallback code on nonzero return.
  - `getTargetKernelExecMode` inspects `__kmpc_target_init` and kernel environment globals to identify generic kernel mode.
- Parallel:
  - `createParallel` builds region blocks, models thread-id arguments, invokes body/private/finalization callbacks, records outline info, and later replaces the temporary outlined call.
  - Host path uses `hostParallelCallback` to emit `__kmpc_fork_call` or `__kmpc_fork_call_if`.
  - Device path uses `targetParallelCallback`, `__kmpc_parallel_60`, and for generic kernels creates a wrapper via `createTargetParallelWrapper`.
- Tasks:
  - `createTask` lowers OpenMP tasks through `__kmpc_omp_task_alloc`, optional affinity registration, detach event setup, shared capture copying, dependency handling, priority field population, and conditional `if` task paths using `__kmpc_omp_task_begin_if0` / complete.
  - `createTaskloop` outlines loop bodies, creates fake bound/thread-id arguments, builds optional task duplication function, allocates task objects, copies shareds, and calls `__kmpc_taskloop`.
  - `createTaskgroup`, `createTaskwait`, and `createTaskyield` emit corresponding runtime calls.
- Sections:
  - `createSections` builds a canonical loop over section indices and dispatches section callbacks through a `switch`.
  - `createSection` wraps an inlined cancellable section region.
- Reductions:
  - CPU path `createReductions` builds a type-erased reduction list, calls `__kmpc_reduce`/`__kmpc_reduce_nowait`, emits non-atomic and atomic reduction paths, and populates an outlined reduction function.
  - GPU path `createReductionsGPU` builds reduction helper functions:
    - `_omp_reduction_shuffle_and_reduce_func`
    - `_omp_reduction_inter_warp_copy_func`
    - list/global copy and reduce helpers for teams reductions.
  - GPU reductions use runtime shuffle helpers, transfer storage global `__openmp_nvptx_data_transfer_temporary_storage`, warp/lane IDs, and `__kmpc_nvptx_*_reduce_nowait_v2`.
  - By-ref reductions include descriptor-aware handling through `DataPtrPtrGen` and `generateReductionDescriptor`.
- Scan:
  - `createScan`, `emitScanBasedDirectiveDeclsIR`, `emitScanReduction`, and related helpers allocate scan buffers, emit input/scan phases, use masked master allocation/free, barriers, and a log-step scan algorithm.
- Loops:
  - `createLoopSkeleton`, `calculateCanonicalLoopTripCount`, and `createCanonicalLoop` build normalized loops from start/stop/step or explicit trip count.
  - `applyStaticWorkshareLoop` emits static runtime init/fini calls and maps canonical IVs to runtime-assigned bounds.
  - `applyStaticChunkedWorkshareLoop` builds an outer dispatch loop for chunked static scheduling, adds loop parallel-access metadata, and rewires the original canonical loop.
  - The chunk ends during `applyWorkshareLoopTarget`, after setup for device-side target loop outlining.

Dependencies and integration role:

- Heavy LLVM IR dependencies: `IRBuilder`, `BasicBlock`, `Function`, `GlobalVariable`, `Constant`, `DebugLoc`, metadata, attributes, `DataLayout`, PHIs, GEPs, loads/stores, branches.
- Analysis/transform dependencies include `CodeExtractor`, `DominatorTree`, `PostDominatorTree`, `LoopInfo`, pass manager pieces, and block utilities.
- OpenMP-specific definitions come from `OMPIRBuilder.h`, `OMPGridValues.h`, `OMPKinds.def`, OpenMP directive/schedule enums, runtime function IDs, and offloading metadata utilities.
- This file is an integration layer between frontends such as Clang/Flang-style OpenMP lowering and the OpenMP host/device runtimes. It materializes ABI-sensitive runtime calls and expected helper-function signatures.

Risks and fragile areas:

- Runtime ABI coupling is high: argument order, pointer address spaces, struct layouts, flags, and callback metadata must match libomp/libomptarget/device RTL expectations.
- Many paths rely on structural assumptions enforced by `assert`, such as one use of outlined functions, valid canonical loop shape, known fake argument ordering, and expected `CodeExtractor` output.
- Address-space handling is delicate for target devices, especially zero address space arguments, alloca address spaces, shared memory allocation, and pointer casts.
- CFG surgery is extensive; misplaced insertion points or missing terminators can produce invalid IR.
- Reduction code is complex and type-sensitive, especially GPU by-ref/descriptor reductions, mixed element sizes, volatile shared transfer storage, and runtime shuffle width handling.
- Task priority writes manually index assumed `kmp_task_t` fields; this is ABI-sensitive.
- Scan lowering visibly supports inclusive scans only in some paths and has TODOs around finalization/destructors.
- Several comments note limited alloca hoisting support and potential issues with dynamic allocation sizes or `-O0`.

Study notes:

- Start with the lifecycle: construct IR with callbacks, store `OutlineInfo`, then `finalize` extracts regions and post-processes outlined functions.
- Track insertion points carefully; most APIs accept both alloca IP and codegen IP because OpenMP lowering must separate allocation, body, and finalization placement.
- For loops, understand `CanonicalLoopInfo` first. Worksharing transforms assume a normalized IV from `0` to trip count and rewrite it after runtime scheduling.
- For target/device behavior, compare host callbacks with target callbacks: host emits fork calls; device often outlines and calls DeviceRTL helpers.
- For reductions, separate CPU runtime reduction flow from GPU hierarchical reduction flow; they share reduction callbacks but build very different helper IR.

### Chunk 2: `chunk-12bd1f691353-00002-of-00003`

## `sources/llvm-project/llvm/lib/Frontend/OpenMP/OMPIRBuilder.cpp`

Visible chunk covers the IRBuilder’s heavy-lowering path for OpenMP loops, SIMD/unroll metadata, synchronization regions, atomics, and especially target/offload outlining and registration. It is CFG-surgery code: it mutates canonical loops, outlines regions into helper functions, builds runtime ABI calls, and emits module metadata/globals used by libomp/libomptarget.

- **Purpose:** lower high-level OpenMP constructs into LLVM IR plus OpenMP runtime calls. In this chunk that includes worksharing schedules, loop transforms (`collapseLoops`, `tileLoops`, `fuseLoops`), SIMD/unroll hints, `single/scope/critical/ordered`, atomics, target region outlining, target-data mapping arrays, target tasks, and offload entry metadata.
- **Important symbols/configuration:** `applyWorkshareLoop` dispatches schedule lowering; `applyDynamicWorkshareLoop` rewrites a canonical loop into an outer dispatch loop using `__kmpc_dispatch_*`; `collapseLoops`/`tileLoops`/`fuseLoops` rebuild loop nests and invalidate old `CanonicalLoopInfo`; `applySimd`, `unrollLoopFull`, `unrollLoopPartial`, `computeHeuristicUnrollFactor` attach metadata or derive factors using `TargetMachine`/TTI/SE; `EmitOMPInlinedRegion`, `emitCommonDirectiveEntry/Exit`, `emitIfClause`, `emitBlock` are the generic structured-region helpers reused by `createSingle`, `createScope`, `createCritical`, `createOrderedThreadsSimd`, `createTeams`, `createDistribute`.
- **Target/offload path:** `createOutlinedFunction` creates the outlined target/kernel helper, forwards `target-cpu`/`target-features`, adds an extra trailing `dyn_ptr` ABI parameter, optionally emits device-side `createTargetInit`/`createTargetDeinit`, rewrites live-ins to arguments, then repairs debug records in `FixupDebugInfoForOutlinedFunction`. `createTarget`, `emitTargetCall`, `emitTargetTask`, and `emitTargetTaskProxyFunction` form the host-side launch pipeline: map info is materialized, a kernel-launch helper is outlined, optional deferred target tasks are allocated via `__kmpc_omp_target_task_alloc`, and proxy functions repack task/shared/offloading-array data before calling the launch helper.
- **Mapping/runtime ABI details:** `emitOffloadingArrays`, `emitOffloadingArraysArgument`, `emitNonContiguousDescriptor`, `emitUserDefinedMapper`, `emitUDMapperArrayInitOrDel`, `createOffloadMaptypes`, `createOffloadMapnames`, and mapper helpers build the `baseptrs/ptrs/sizes/maptypes/mapnames/mappers` arrays expected by `__tgt_target_*`/mapper runtime APIs. Non-contiguous mappings are lowered into explicit descriptor arrays. Device-pointer privatization is tracked in `Info.DevicePtrInfoMap`.
- **Offload registration/metadata:** `createOffloadEntry`, `createOffloadEntriesAndInfoMetadata`, `loadOffloadInfoMetadata`, `registerTargetGlobalVariable`, `getAddrOfDeclareTargetVar`, and `OffloadEntriesInfoManager` manage target-region IDs, declare-target globals, host/device metadata replay, and `.requires` emission. This is the bridge between per-region lowering and module-level offload tables.
- **Atomics:** `createAtomicRead/Write/Update/Capture/Compare` lower OpenMP atomics onto LLVM atomics or libcalls (`AtomicInfo`) for struct-sized values. `emitAtomicUpdate` prefers `atomicrmw` when legal, otherwise builds explicit cmpxchg retry loops. `createAtomicCompare` has special float `==` handling to preserve OpenMP/IEEE semantics for `-0.0/+0.0` and NaNs, avoiding raw bitwise cmpxchg mismatches. `checkAndEmitFlushAfterAtomic` adds OpenMP flushes for stronger orderings.
- **Dependencies visible in chunk:** LLVM IR mutation APIs (`IRBuilder`, `BasicBlock`, `PHINode`, `CodeExtractor`), loop analyses (`LoopInfo`, `LoopAnalysis`, `ScalarEvolution`, `DominatorTree`, TTI), backend target data (`TargetMachine`, target attributes like NVVM/AMDGPU), offloading support (`offloading::emitOffloadingEntry`), and OpenMP runtime enums/functions (`OMPRTL___kmpc_*`, `OMPRTL___tgt_*`).
- **Integration role:** this is a central frontend-to-runtime lowering layer. Frontends provide structured callbacks and mapping info; this builder turns them into runtime ABI calls, outlined helper functions, target kernel metadata, and optimizer-visible loop metadata.
- **Risks:** many hard ABI assumptions are explicit: runtime loop dispatch only supports 32/64-bit IVs; target outlining assumes device arguments are pointers or `i64`; many transformations require valid canonical-loop shape and then immediately `invalidate()` it; CFG rewriting plus `DeleteDeadBlocks` can easily break stale analyses; SIMD if-versioning shares loop backedges and therefore limits metadata placement; offload registration depends on linkage/visibility/device-mode subtleties; atomics on structs fall back to libcalls and cmpxchg loops.
- **Study notes:** easiest traces in this chunk are `createTarget -> emitTargetOutlinedFunction -> createOutlinedFunction -> emitTargetCall/emitTargetTask`, `applyWorkshareLoop -> applyDynamicWorkshareLoop`, and `emitOffloadingArrays -> emitOffloadingArraysArgument -> __tgt_* runtime call setup`. Keep in mind this is a partial file view; several helpers it calls are defined outside the chunk.

### Chunk 3: `chunk-12bd1f691353-00003-of-00003`

## `sources/llvm-project/llvm/lib/Frontend/OpenMP/OMPIRBuilder.cpp`

This chunk covers two areas: final handling of OpenMP offload global-variable entries and `CanonicalLoopInfo` utilities for representing and validating LLVM IR loops used by the OpenMP IR builder.

Important symbols:

- `OffloadEntriesInfoManager::actOnDeviceGlobalVarEntriesInfo(...)`
  - Iterates `OffloadEntriesDeviceGlobalVar`.
  - Invokes a caller-provided action with each entry key/value.
  - Depends on the manager’s internal map-like storage and callback type `OffloadDeviceGlobalVarEntryInfoActTy`.

- Device global-var entry registration logic
  - Updates an existing entry if `VarName` already exists and its size is unset.
  - Inserts new entries with `try_emplace`.
  - Treats `OMPTargetGlobalVarEntryIndirect` and `OMPTargetGlobalVarEntryIndirectVTable` specially by storing `VarName.str()` as the final string field; other flags store an empty string.
  - Increments `OffloadingEntriesNum` only on new insertions.

- `CanonicalLoopInfo::collectControlBlocks`
  - Appends structural loop-control blocks: preheader, header, condition, latch, exit, after.
  - Explicitly excludes the body entry block because body CFG may be arbitrary.

- `CanonicalLoopInfo::getPreheader`
  - Finds the predecessor of `Header` that is not `Latch`.
  - Assumes canonical loop shape and calls `llvm_unreachable` if no preheader exists.

- `CanonicalLoopInfo::setTripCount`
  - Replaces operand 1 of the first instruction in `Cond`.
  - Assumes that instruction is a comparison of induction variable against trip count.
  - Revalidates under debug builds with `assertOK()`.

- `CanonicalLoopInfo::mapIndVar`
  - Rewrites external uses of the canonical induction variable.
  - Skips uses in `Cond` and `Latch` so loop-control semantics remain intact.
  - Calls an updater callback that may create a transformed IV, then replaces collected uses with the returned value.

- `CanonicalLoopInfo::assertOK`
  - Debug-only verifier for the canonical loop contract.
  - Checks CFG shape, block terminators, successor/predecessor relationships, PHI placement, induction-variable initialization/increment, trip-count type, and compare predicate.
  - The loop form expected here is:
    - preheader unconditionally branches to header
    - header unconditionally branches to condition block
    - condition branches to body or exit
    - latch unconditionally branches back to header
    - exit unconditionally branches to after
  - IV must be an integer PHI in `Header`, initialized to zero from preheader, incremented by one in latch.
  - Exit condition must compare IV against trip count using `ICMP_ULT`.

- `CanonicalLoopInfo::invalidate`
  - Clears core block pointers: `Header`, `Cond`, `Latch`, `Exit`.
  - Does not clear every derived block accessor target visible in this chunk, so validity likely depends on `isValid()` checking these core fields.

Dependencies visible in the chunk include LLVM IR types and helpers such as `BasicBlock`, `Instruction`, `Value`, `Use`, `PHINode`, `CmpInst`, `CondBrInst`, `UncondBrInst`, `BinaryOperator`, `ConstantInt`, `IntegerType`, `predecessors`, `isa`, `cast`, `dyn_cast`, `SmallVector`, `SmallVectorImpl`, `function_ref`, `assert`, and `llvm_unreachable`.

Integration role: this code enforces and manipulates the canonical loop shape consumed by OpenMP IR generation/transformation logic. The offload-entry manager side provides registry traversal and insertion/update behavior for device global variables used by OpenMP target offloading.

Risks and sharp edges:

- The canonical loop routines are assertion-heavy and assume well-formed IR; misuse in release builds may produce invalid IR rather than a graceful error.
- `setTripCount` assumes the first instruction of `Cond` is the relevant comparison.
- `mapIndVar` only protects uses in `Cond` and `Latch`; other structural/control uses outside those blocks will be rewritten.
- `getPreheader` assumes exactly one non-latch predecessor is the preheader.
- The debug assertion message says “signed less-than comparison” while the checked predicate is `ICMP_ULT`, an unsigned comparison.
- Offload global-var insertion relies on `try_emplace`; if an existing entry has nonzero size, the later registration is ignored except for the early update path.

Study notes: understand the exact CFG invariant before touching loop transformations here. Most methods are small because the representation is strict: the power comes from assuming a very particular LLVM IR shape and validating it aggressively in debug builds.
