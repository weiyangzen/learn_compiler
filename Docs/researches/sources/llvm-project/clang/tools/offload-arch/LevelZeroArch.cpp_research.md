# Research: sources/llvm-project/clang/tools/offload-arch/LevelZeroArch.cpp

Source group: `group-006102-cbdfef6f0c7f`
Grouped report: `Docs/researches/groups/group-006102-cbdfef6f0c7f_research.md`

## `sources/llvm-project/clang/tools/offload-arch/LevelZeroArch.cpp`
- Purpose: implements Intel GPU detection via dynamically loaded Level Zero APIs.
- Important symbols/config: locally redeclares enough Level Zero types/constants/functions to avoid SDK dependency; wrapper macros store symbol pointers and convert calls to error-checked wrappers; `printGPUsByLevelZero` enumerates GPU drivers/devices and prints `DeviceProperties.name`.
- Dependencies/integration/risk: depends on `libze_loader.so` and LLVM dynamic loading; called from `OffloadArch.cpp`. Risk is ABI drift from manually mirrored Level Zero declarations and failure if required symbols are absent or changed.
