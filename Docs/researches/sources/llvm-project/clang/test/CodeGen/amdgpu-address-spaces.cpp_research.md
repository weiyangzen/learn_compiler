# Research: sources/llvm-project/clang/test/CodeGen/amdgpu-address-spaces.cpp

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/amdgpu-address-spaces.cpp`
Purpose: checks C++ spelling of AMDGPU/OpenCL address-space attributes on globals and their use inside a kernel. Important symbols/config: globals `a`-`u`, `aaa`, `bbb`, attributes `opencl_global/generic/constant/local/private`, `address_space(N)`, `loader_uninitialized`, and kernel `foo`; integration is attribute-to-IR-address-space mapping and code object version metadata emission. Risks/study notes: both OpenCL named spaces and raw numeric spaces must map consistently, including unusual values like `999`.
