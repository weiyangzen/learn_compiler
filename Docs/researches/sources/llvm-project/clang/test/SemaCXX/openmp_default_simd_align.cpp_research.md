# Research: sources/llvm-project/clang/test/SemaCXX/openmp_default_simd_align.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/openmp_default_simd_align.cpp`
Tests `__builtin_omp_required_simd_align` on types only, including member `decltype`, incomplete types, arrays, unions, invalid records, and templates. The key behavior is rejecting expressions / incomplete types while still computing alignments for valid type forms. Integration is builtin semantic checking and type completion; ABI relevance comes from alignment computation.
