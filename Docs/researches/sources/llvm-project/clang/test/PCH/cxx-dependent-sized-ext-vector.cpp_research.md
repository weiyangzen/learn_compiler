# Research: sources/llvm-project/clang/test/PCH/cxx-dependent-sized-ext-vector.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx-dependent-sized-ext-vector.cpp`
Purpose: checks dependent `ext_vector_type(N)` aliases retain template-dependent semantics through PCH. Important symbol is `template<typename T, int N> using vec = T __attribute__((ext_vector_type(N)));`, with later instantiation `vec<float,0>`. Dependencies/integration: attribute arguments dependent on non-type template params. Risk/study note: the failure intentionally appears only at instantiation time.
