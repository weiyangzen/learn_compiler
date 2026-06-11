# Research: sources/llvm-project/clang/test/CodeGenCXX/amdgpu-float16.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/amdgpu-float16.cpp`
- Purpose: Backend codegen test that `_Float16` arithmetic on AMDGPU uses native f16 instructions only on GPUs that support them.
- Key points: for `gfx803+`, `x+y`, `x-y`, `x*y`, and `x/y` should use `v_*_f16`; for `gfx701`, the `NOF16` checks expect f32 instruction sequences instead. Risks/study notes: this is assembly-level target-feature coverage, not LLVM IR checking.
