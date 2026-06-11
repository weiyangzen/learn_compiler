# Research: sources/llvm-project/clang/lib/CIR/Dialect/Transforms/LoweringPrepare.cpp

Source group: `group-004869-351d0234c790`
Grouped report: `Docs/researches/groups/group-004869-351d0234c790_research.md`

## `sources/llvm-project/clang/lib/CIR/Dialect/Transforms/LoweringPrepare.cpp`
- Purpose: implements `LoweringPreparePass`, the late CIR-to-CIR normalization pass that expands higher-level CIR constructs into forms easier for LLVM lowering: complex casts/arithmetic, array ctor/dtor loops, global/static initialization, TLS wrappers, CUDA/HIP registration, trivial-copy calls, constant aggregate stores, and three-way comparisons.
- Important symbols/configuration: pass state caches `mlirModule`, `astCtx`, `symbolTables`, initializer lists/maps, TLS wrapper maps, guard maps, and `cudaKernelMap`; helpers like `buildRuntimeFunction`, `getOrCreateRuntimeVariable`, `getOrCreateConstAggregateGlobal`, `emitCXXGuardedInitIf`, `buildCXXGlobalInitFunc`, `buildCUDAModuleCtor`; target/ABI behavior depends heavily on `clang::ASTContext`, `TargetCXXABI`, `TargetInfo`, TLS model, CUDA/HIP language options, and CIR `ComplexRangeKind`.
- Dependencies/integration: sits in the CIR pipeline after target/C++ ABI lowering; rewrites `cir.*` ops in-place using `CIRBaseBuilderTy`, updates module ctor/dtor attrs, and relies on MLIR symbol lookup plus runtime names like `__cxa_*`, `__tls_init`, `__cudaRegisterFatBinary`; GPU support reads the fatbin file from the VFS and emits wrapper globals/functions.
- Risks: many explicit NYI/assert paths (`guardAbortOnException`, non-threadsafe non-local guarded init, no inline atomics fallback, Apple ARM64 method ABI elsewhere, HIP missing cases, OpenMP float semantics, fast-math flags, various CIR missing-feature guards); symbol-table cache correctness is manual and documented as an invariant; several transforms assume specific region/block shapes.
- Study notes: key areas are static local guarding, TLS ordered vs unordered init, how dtor regions are converted to `__cxa_atexit` calls, complex math selection strategy (algebraic vs Smith vs libcalls), and why some `get_global` TLS ops are intentionally not rewritten inside ctor/dtor regions.
