# Research: sources/llvm-project/clang/tools/offload-arch/CMakeLists.txt

Source group: `group-006102-cbdfef6f0c7f`
Grouped report: `Docs/researches/groups/group-006102-cbdfef6f0c7f_research.md`

## `sources/llvm-project/clang/tools/offload-arch/CMakeLists.txt`
- Purpose: builds the `offload-arch` tool and installs legacy symlink names.
- Important symbols/config: links LLVM `Support` and `clangBasic`; sources are `OffloadArch.cpp`, `NVPTXArch.cpp`, `AMDGPUArchByKFD.cpp`, `AMDGPUArchByHIP.cpp`, `LevelZeroArch.cpp`; creates symlinks `amdgpu-arch` and `nvptx-arch`.
- Dependencies/integration/risk: build-system glue defining tool composition and legacy binary compatibility. Study note: the symlinks explain the `argv[0]`-based vendor override logic in `OffloadArch.cpp`.
