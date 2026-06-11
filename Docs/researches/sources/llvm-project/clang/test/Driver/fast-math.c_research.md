# Research: sources/llvm-project/clang/test/Driver/fast-math.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/fast-math.c`
Purpose: exhaustive driver mapping test from GCC-style FP flags to cc1 options: no-infs/nans, finite-math-only, reassociation, reciprocal, denormals, errno, trapping, contract mode, complex range, fast-math umbrella, target defaults, and strict float-cast overflow. Role: principal specification of floating-point CLI lowering. Risk: extremely combinatorial and order-sensitive; study by following umbrella flags (`-ffast-math`, `-funsafe-math-optimizations`) and then exceptions/negations.
