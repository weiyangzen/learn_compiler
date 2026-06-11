# Research: sources/llvm-project/llvm/include/llvm/Frontend/OpenMP/OMPIRBuilder.h

Source group: `group-006196-2e3d7473ab3b`
Grouped report: `Docs/researches/groups/group-006196-2e3d7473ab3b_research.md`

## `sources/llvm-project/llvm/include/llvm/Frontend/OpenMP/OMPIRBuilder.h`

Purpose: public declaration surface for LLVM’s OpenMP IR construction layer. It exposes helper CFG splicing/splitting utilities, configuration/state objects, offload-entry bookkeeping, canonical loop abstractions, scan-reduction state, and the main `OpenMPIRBuilder` API that lowers OpenMP directives into LLVM IR plus runtime calls.

Important symbols/configuration:
- `OpenMPIRBuilderConfig`: central lowering configuration for host vs target-device, GPU mode, offload requirements, naming separators, target triples, grid values, default address space, runtime calling convention, and `requires` flags. Many getters `assert` that the option was initialized.
- `TargetRegionEntryInfo`: stable identity for target kernels/offload entries using parent name, device/file IDs, line, and per-location count. `KernelNamePrefix` is `__omp_offloading_`.
- `OffloadEntriesInfoManager`: registry for target-region entries and declare-target globals. Tracks emission order and flags, with distinct entry classes:
  - `OffloadEntryInfoTargetRegion`
  - `OffloadEntryInfoDeviceGlobalVar`
- `OpenMPIRBuilder`: very large façade exposing directive builders (`createParallel`, `createTask`, `createTarget`, `createSections`, `createReductions`, `applyWorkshareLoop`, etc.), runtime-function lookup, source-location/`ident_t` creation, offload array emission, target launch support, atomic lowering, `declare simd` ABI annotation, and loop transformations.
- `CanonicalLoopInfo`: normalized loop-control abstraction with fixed preheader/header/cond/body/latch/exit/after shape, logical IV starting at zero, trip-count accessors, and explicit invalidation after transformations.
- `ScanInfo`: mutable state container for lowering OpenMP scan reductions, including special blocks for before/after-scan phases and temp-buffer mapping.

Dependencies:
- Strongly coupled to LLVM IR infrastructure: `IRBuilder`, `Module`, `Function`, `BasicBlock`, `Value`, `Type`, `DebugLoc`, `LoopInfo`, `CodeExtractor`, `ValueMap`, `WeakTrackingVH`.
- Coupled to OpenMP enums/runtime metadata from `OMPConstants.h` and GPU grid info from `OMPGridValues.h`.
- Uses `llvm::AtomicInfo` as a base for OpenMP atomic lowering customization.
- Depends on target/runtime concerns via `Triple`, calling convention, address spaces, and emitted runtime entrypoints such as `__kmpc_*` / `__tgt_*` families (named in comments and function purposes).

Integration role:
- This header is the contract between frontends/lowering layers (Clang, Flang, MLIR) and LLVM’s OpenMP IR generation utilities.
- It sits above raw IR construction: callers provide insertion points, callbacks for body generation/privatization/finalization/reduction codegen, and mapping metadata; the builder manages CFG skeletons, outlining queues, runtime ABI calls, offload metadata, and canonical loop structure.
- Offloading support is a major concern: host/device modes, target entry naming/registration, mapping arrays, mapper support, kernel launch argument packing, and metadata round-tripping for device compilation are all declared here.

Risks / sharp edges visible in the API:
- Heavy statefulness: `initialize()` must run before use; `finalize()` outlines queued regions later; many APIs depend on internal builder insertion-point discipline.
- Many methods can invalidate `InsertPoint`s or `CanonicalLoopInfo` objects after transformations; comments repeatedly warn about this.
- Configuration misuse is easy: optional config values are asserted on access rather than validated at type level.
- Offload bookkeeping is order-sensitive (`Order`, counters, unique names) and host/device behavior diverges, increasing ABI/metadata mismatch risk.
- Callback-heavy design means correctness depends on callers respecting contracts around allocas, block splitting, terminators, and side-effect placement.
- Atomic and reduction APIs expose many flags/modes (`by-ref`, GPU teams reduction, failure ordering, neg-zero handling), suggesting high semantic complexity and substantial room for frontend/runtime mismatches.

Study notes:
- Read this file as an API map, not an implementation source. The key conceptual clusters are: directive builders, canonical loops, offload entry management, target data/launch plumbing, reductions, atomics, and `declare simd`.
- For understanding lowering flow, start with `OpenMPIRBuilderConfig`, `LocationDescription`, `BodyGenCallbackTy`, `FinalizeCallbackTy`, then `createParallel`, `createCanonicalLoop`, `applyWorkshareLoop`, `createTarget`, and `createReductions`.
- For loop-associated work, `CanonicalLoopInfo` is the essential abstraction; most transformations assume normalized loops and then invalidate/rebuild them.
- For offloading, track `TargetRegionEntryInfo` -> `OffloadEntriesInfoManager` -> `TargetDataInfo` / `MapInfosTy` -> `emitKernelLaunch` / metadata emission.
- Since this is declarations only, behavior details such as exact runtime calls, metadata shapes, and ABI naming rules must be confirmed in corresponding `.cpp` implementations.
