# Research: sources/llvm-project/clang/test/OpenMP/amdgpu_throw_trap.cpp

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/amdgpu_throw_trap.cpp`
Purpose: codegen/assembly-level test that AMDGPU target-device compilation lowers `throw` to a trap instead of EH runtime calls, while x86 target-device compilation still calls `__cxa_throw`. Important symbol is `foo()` inside `declare target`; checks are assembly-text based (`s_trap` vs `__cxa_throw`). Dependencies are target-specific exception lowering under `-fopenmp-is-target-device`. Risk/study note: this is a direct backend behavior assertion, not a semantic test.
