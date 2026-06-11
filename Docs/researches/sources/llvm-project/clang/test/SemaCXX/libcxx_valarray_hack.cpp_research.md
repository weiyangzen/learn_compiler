# Research: sources/llvm-project/clang/test/SemaCXX/libcxx_valarray_hack.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/libcxx_valarray_hack.cpp`
- `Purpose / integration`: Simulates libc++ `<valarray>` explicit-instantiation declarations on internal-linkage constructors/destructors and checks Clang’s special-case tolerance only for the library pattern.
- `Key points`: The faux header is included via `BE_THE_HEADER` with `#pragma GCC system_header`; `std::valarray<size_t>` ctor/dtor extern templates are accepted, while user code `extern template void foo<int>::x();` still errors. Study note: the test separates “hack retained for system header” from ordinary semantic rules.
