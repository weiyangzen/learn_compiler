# Research: sources/llvm-project/clang/test/CodeGenCXX/aarch64-mangle-sve-fixed-vectors.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/aarch64-mangle-sve-fixed-vectors.cpp`
Purpose: checks mangling for fixed-length SVE vector typedefs built from scalable types plus `arm_sve_vector_bits(N)`. The template wrapper `S<T>` forces the fixed-length type spelling `__SVE_VLSI...LjNEE` to appear in mangled names for several bit-width configurations. This is type-identity coverage across target vector lengths; risk is either dropping the fixed-length wrapper or encoding the wrong `N`.
