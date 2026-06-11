# Research: sources/llvm-project/clang/test/Headers/amdgcn-openmp-device-math-complex.cpp

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Headers/amdgcn-openmp-device-math-complex.cpp`
Purpose: C++ companion for AMDGCN OpenMP complex math. Important symbols are `std::complex<T>` calls to `sin`, `cos`, `exp`, `atan`, and `acos`; integration role is proving wrapper headers provide device-usable complex math without stray undeclared non-OpenMP functions, with `CHECK-NOT: declare.*@[^_]` as the key safety guard.
