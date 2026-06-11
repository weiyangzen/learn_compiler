# Research: sources/llvm-project/clang/test/Driver/linker-wrapper-hip-amdgcnspirv.c

Source group: `group-005811-928a22654cff`
Grouped report: `Docs/researches/groups/group-005811-928a22654cff_research.md`

## `sources/llvm-project/clang/test/Driver/linker-wrapper-hip-amdgcnspirv.c`
Purpose: regression test for HIP AMD SPIR-V target spelling passed to `clang-offload-bundler`. Important symbol is the expected `-targets=...,hip-spirv64-amd-amdhsa--amdgcnspirv` string; integration role is correct offload triple canonicalization in the linker wrapper. Study note: this is narrowly targeted at a previously broken runtime-recognition path.
