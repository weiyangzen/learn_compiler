# Research: sources/llvm-project/clang/test/Driver/gpu-libc.c

Source group: `group-005810-c31c1f5104f5`
Grouped report: `Docs/researches/groups/group-005810-c31c1f5104f5_research.md`

## `sources/llvm-project/clang/test/Driver/gpu-libc.c`
Purpose: tests GPU libc/sysroot header search and when device linkers get `-lc` during offloading. Important configuration covers AMDGPU/NVPTX internal include paths, suppression with `-nogpuinc`/`-nostdinc`/`-nobuiltininc`, OpenMP device-linker `-lc`, and explicit absence of `-lc` for HIP/CUDA compilation modes that should not add it. Study note: this file is about driver/toolchain header/runtime injection, not libc implementation.
