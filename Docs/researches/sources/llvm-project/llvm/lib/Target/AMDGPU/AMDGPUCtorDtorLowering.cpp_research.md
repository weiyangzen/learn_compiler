# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCtorDtorLowering.cpp

Source group: `group-006431-b65bf9aab370`
Grouped report: `Docs/researches/groups/group-006431-b65bf9aab370_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCtorDtorLowering.cpp`
Purpose: Lowers `llvm.global_ctors`/`llvm.global_dtors` into special AMDGPU kernel entry points that walk linker-provided init/fini arrays.  
Key symbols/config: `createInitOrFiniKernelFunction`, `createInitOrFiniCalls`, `createInitOrFiniKernel`, `lowerCtorsAndDtors`, plus legacy/new PM pass wrappers. Generated kernels are named `amdgcn.device.init` and `amdgcn.device.fini`, use `AMDGPU_KERNEL`, flat work-group size `1,1`, and get `device-init`/`device-fini` attrs.  
Dependencies/integration: relies on linker symbols `__init_array_*` / `__fini_array_*`, AMDGPU global address space pointers, `appendToUsed`, and module-pass infrastructure.  
Risks/study notes: ctor callbacks are invoked forward, dtor callbacks reverse; file intentionally assumes no ctor arguments are passed; if a kernel with the reserved name already exists, creation is skipped.
