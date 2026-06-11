# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/CMakeLists.txt

Source group: `group-006452-d370a8f1b00d`
Grouped report: `Docs/researches/groups/group-006452-d370a8f1b00d_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/CMakeLists.txt`
- Purpose: builds the `LLVMAMDGPUDesc` component library for AMDGPU MC target-description code.
- Important configuration: compiles MC/backend/printer/streamer sources for both AMDGPU and R600; links against `AMDGPUInfo`, `AMDGPUUtils`, `BinaryFormat`, `CodeGenTypes`, `Core`, `MC`, `Support`, `TargetParser`; adds the library to the `AMDGPU` component.
- Dependencies: build graph makes this library the aggregation point for the MC description subset shown here.
- Integration role: CMake registration ensures these sources participate in the AMDGPU backend build and expose their symbols to the rest of LLVM.
- Risks/study notes: source list order is conventional, not semantic, but missing a file here would silently drop target functionality from the component.
