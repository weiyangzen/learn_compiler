# Research: sources/llvm-project/clang/cmake/caches/HLSL.cmake

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/cmake/caches/HLSL.cmake`
Preset for HLSL/DirectX-focused clang builds: enables `Native;SPIRV`, experimental `DirectX`, projects `clang;clang-tools-extra`, and `CLANG_ENABLE_HLSL`. Optional distribution modes package HLSL resource headers and offload test-suite prerequisites, with a fatal check for external `OffloadTest` when requested. Integration role is enabling DXIL/HLSL toolchain workflows; risk is dependency on external project registration for offload distribution.
