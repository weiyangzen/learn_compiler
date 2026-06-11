# Research: sources/llvm-project/clang/lib/Headers/ppc_wrappers/x86gprintrin.h

Source group: `group-004939-8b3a48c01af8`
Grouped report: `Docs/researches/groups/group-004939-8b3a48c01af8_research.md`

## `sources/llvm-project/clang/lib/Headers/ppc_wrappers/x86gprintrin.h`
Purpose: umbrella for scalar x86 GPR-oriented intrinsic emulation on PowerPC. It just includes `bmiintrin.h` and `bmi2intrin.h` behind a guard. Integration role is structural: higher-level wrapper headers include this to get non-SIMD x86 bit-manipulation support. Study note: the actual semantics live entirely in the two included files.
