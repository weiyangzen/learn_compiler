# Research: sources/llvm-project/clang/test/Headers/nvptx_device_math_sin.c

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/nvptx_device_math_sin.c`
- Purpose: Checks slow vs approximate transcendental selection for C NVPTX OpenMP device math under fast-math flags.
- Notes: `math()` should use `__nv_sinf`/`__nv_sin` normally, but `__nv_fast_sinf` for float when `-fgpu-approx-transcendentals -ffast-math` is present; this is a precision-policy regression test.
