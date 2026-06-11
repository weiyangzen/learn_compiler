# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AsmParser/CMakeLists.txt

Source group: `group-006446-b4db90263300`
Grouped report: `Docs/researches/groups/group-006446-b4db90263300_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AsmParser/CMakeLists.txt`
- Builds the `LLVMAMDGPUAsmParser` component library from a single implementation file: `AMDGPUAsmParser.cpp`.
- Link-time dependencies are LLVM AMDGPU descriptor/info/util layers plus generic MC/parser infrastructure: `AMDGPUDesc`, `AMDGPUInfo`, `AMDGPUUtils`, `CodeGenTypes`, `MC`, `MCParser`, `Support`, `TargetParser`.
- `ADD_TO_COMPONENT AMDGPU` makes this parser library part of the broader AMDGPU target component, so assembler parsing is packaged with the rest of the backend.
- Integration role: this is the build entry point for AMDGPU assembly parsing; the actual parser logic is elsewhere, but this file defines the component boundary and required lower layers.
- Risk/study note: because the library is thinly declared here, dependency changes in `AMDGPUAsmParser.cpp` must be mirrored in `LINK_COMPONENTS` or the target will fail to link.
