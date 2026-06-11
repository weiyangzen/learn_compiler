# Research: sources/llvm-project/clang/test/OpenMP/declare_simd_aarch64.cpp

Source group: `group-005847-492f56704025`
Grouped report: `Docs/researches/groups/group-005847-492f56704025_research.md`

## `sources/llvm-project/clang/test/OpenMP/declare_simd_aarch64.cpp`
- Purpose: C++ AArch64 ABI test for overloaded `declare simd` functions under Neon and SVE.
- Important symbols/config: overloaded `f(double)` and `f(float)`, loops `aaa(double*)` and `aaa(float*)`, `ADVSIMD` vs `SVE` symbol expectations.
- Dependencies: C++ name mangling plus AArch64 vector ABI backends for both fixed-width and scalable vectors.
- Integration role: confirms overloads produce distinct vector clone names with the correct base mangled function spelling.
- Risks/study notes: the negative checks guard against accidentally retaining scalar symbol names in ABI lists.
