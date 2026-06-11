# Research: sources/llvm-project/clang/test/Driver/offload-target.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/offload-target.c`
- Purpose: validates `--offload-targets=` target deduction for SYCL, HIP, CUDA, and OpenMP.
- Important configuration: expects bindings for `spirv64`, `amdgcn-amd-amdhsa`, `nvptx64-nvidia-cuda`, and `spirv64-amd-amdhsa`; OpenMP case shows two device families in one compile.
- Dependencies/integration: binding-generation test only.
- Risks/study notes: concise map of how offload-target spellings resolve to device toolchains.
