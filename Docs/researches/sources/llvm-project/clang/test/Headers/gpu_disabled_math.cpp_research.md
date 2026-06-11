# Research: sources/llvm-project/clang/test/Headers/gpu_disabled_math.cpp

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/gpu_disabled_math.cpp`
- Purpose: Verifies that defining `__CLANG_GPU_DISABLE_MATH_WRAPPERS` bypasses wrapper libraries and lowers `sin` directly to LLVM intrinsics on AMDGPU and NVPTX CUDA device compilation.
- Notes: `foo(double)` is intentionally minimal; the important integration point is wrapper suppression, with AMDGPU still showing addrspace(5) locals while NVPTX does not.
