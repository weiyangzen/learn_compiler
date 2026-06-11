# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUSwLowerLDS.cpp

Source group: `group-006443-fab085a3de21`
Grouped report: `Docs/researches/groups/group-006443-fab085a3de21_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUSwLowerLDS.cpp`
- Purpose: module pass that software-lowers LDS accesses to dynamically allocated global memory for AddressSanitizer-instrumented AMDGPU code, preserving packed LDS layout and adding redzone poisoning/instrumentation.
- High-level flow:
  - require module flag `nosanitize_address`;
  - gather transitive direct/indirect LDS uses per kernel;
  - create per-kernel software LDS globals/metadata tables;
  - rewrite kernel LDS accesses to offsets inside a malloc’d global buffer;
  - rewrite non-kernel LDS accesses via kernel-id-indexed base/offset tables;
  - optionally instrument newly created global-memory ops for ASan.
- Main data structures: `KernelLDSParameters`, `NonKernelLDSParameters`, `FunctionsAndLDSAccess`, and `AsanInstrumentInfo`.
- Important kernel-side symbols: `buildSwLDSGlobal`, `buildSwDynLDSGlobal`, `populateSwMetadataGlobal`, `populateLDSToReplacementIndicesMap`, `lowerKernelLDSAccesses`, `translateLDSMemoryOperationsToGlobalMemory`, `poisonRedzones`.
- ABI/config details:
  - hidden dyn LDS size is read from implicit arg slot `15` for code object v5+ only;
  - `amdgpu-lds-size` and `MD_absolute_symbol` metadata are updated on synthetic globals;
  - hidden option `amdgpu-asan-instrument-lds` controls post-lowering ASan reinstrumentation.
- Non-kernel integration: kernels accessing LDS indirectly get deterministic kernel IDs; generated base/offset tables let non-kernels map original LDS globals to the correct per-kernel software LDS buffer at runtime using `llvm.amdgcn.lds.kernel.id`.
- Dependencies: AMDGPU ASan/memory utilities, call graph, dominator-tree updater, intrinsic builders, debug info, target machine, AddressSanitizer common helpers.
- Integration role: specialized sanitizer support pass bridging AMDGPU LDS semantics with ASan’s global-memory instrumentation model.
- Risks: transform is complex and ABI-sensitive. It depends on prior ASan instrumentation, kernel hidden-arg conventions, deterministic global ordering, and accurate transitive LDS-use discovery. Dynamic LDS support is explicitly limited to CO v5+. The pass mutates CFGs, inserts malloc/free/barriers, and preserves dominator analyses only conditionally.
- Study notes: the file comment is effectively the design spec. Follow one kernel path first: synthetic LDS pointer global, metadata global, malloc in `{0,0,0}` workitem, barrier, replacement of addrspace(3) ops, free at exit.
