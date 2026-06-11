# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/CMakeLists.txt

Source group: `group-006466-931be8774998`
Grouped report: `Docs/researches/groups/group-006466-931be8774998_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/CMakeLists.txt`
- Purpose: builds the `LLVMAMDGPUUtils` component library.
- Important configuration: sources are `AMDGPUAsmUtils.cpp`, `AMDGPUBaseInfo.cpp`, `AMDGPUDelayedMCExpr.cpp`, `AMDGPUPALMetadata.cpp`, and `AMDKernelCodeTUtils.cpp`.
- Dependencies: links against LLVM components `Analysis`, `BinaryFormat`, `CodeGenTypes`, `Core`, `MC`, `MCParser`, `Support`, and `TargetParser`.
- Integration role: this is the build boundary that places `AMDKernelCodeTUtils.cpp` into the AMDGPU backend utility library and into the broader `AMDGPU` component.
- Study note: any new utility source in this directory needs to be added here or it will not participate in the backend build.
