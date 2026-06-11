# Research: sources/llvm-project/clang/test/Driver/linker-wrapper-hip-no-rdc.c

Source group: `group-005811-928a22654cff`
Grouped report: `Docs/researches/groups/group-005811-928a22654cff_research.md`

## `sources/llvm-project/clang/test/Driver/linker-wrapper-hip-no-rdc.c`
Purpose: tests HIP non-RDC `clang-linker-wrapper` flow when emitting `.hipfb` directly, including per-arch temporary image naming and final bundling. Dependencies are AMDGPU target registration, `lld`, `llvm-offload-binary`, `clang-offload-bundler`, and platform-specific filename normalization (`:` vs `@`); integration role is device-link packaging without relocatable device code. Risk: high external-tool dependence makes failures noisy but valuable.
