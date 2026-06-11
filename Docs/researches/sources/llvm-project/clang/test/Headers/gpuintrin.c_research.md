# Research: sources/llvm-project/clang/test/Headers/gpuintrin.c

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/gpuintrin.c`
- Purpose: Large IR contract test for `<gpuintrin.h>` across AMDGPU, NVPTX, and SPIR-V backends.
- Notes: `foo` exercises the full portable GPU builtin surface (`__gpu_num_blocks*`, thread/block ids, lane ops, ballots, shuffles, prefix scan, exit), and the checks validate backend-specific lowering to LLVM target intrinsics; this file is a key map from abstract header API to backend ABI.
