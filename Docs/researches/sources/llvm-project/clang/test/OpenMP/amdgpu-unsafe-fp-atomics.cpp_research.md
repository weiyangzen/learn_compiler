# Research: sources/llvm-project/clang/test/OpenMP/amdgpu-unsafe-fp-atomics.cpp

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/amdgpu-unsafe-fp-atomics.cpp`
Purpose: ensures `-munsafe-fp-atomics` affects AMDGPU floating-point atomic metadata only where expected. Important symbols are `fv/fx`, `dv/dx`, and device functions `atomic_fadd_f32` / `atomic_fadd_f64`; FileCheck compares `atomicrmw fadd` on float versus double and looks for added `!amdgpu.ignore.denormal.mode` only in the float unsafe mode case. Dependencies are OpenMP declare-target device compilation and AMDGPU atomic metadata emission. Risk/study note: this is a backend contract test more than an OpenMP semantic test.
