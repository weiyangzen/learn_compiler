# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/MCA/CMakeLists.txt

Source group: `group-006451-1610ab9d349b`
Grouped report: `Docs/researches/groups/group-006451-1610ab9d349b_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCA/CMakeLists.txt`
- Purpose: builds the `LLVMAMDGPUTargetMCA` component containing AMDGPU-specific llvm-mca support.
- Important symbols/config:
  - Source list only includes `AMDGPUCustomBehaviour.cpp`.
  - Links against `AMDGPUDesc`, `AMDGPUInfo`, `AMDGPUUtils`, `MC`, `MCA`, `MCParser`, `Support`, `TargetParser`, plus `CodeGenTypes`.
  - `ADD_TO_COMPONENT AMDGPU` ties it into the AMDGPU backend component graph.
- Dependencies: CMake/LLVM component build system.
- Integration role: ensures MCA support is compiled and linked into the AMDGPU target toolchain.
- Risks: missing or incorrect link component declarations would show up as target registration/runtime symbol issues rather than algorithmic bugs.
- Study notes: useful as the dependency boundary for MCA-specific code; there are no tests/config toggles shown here.
