# Research: sources/llvm-project/clang/test/CXX/class/class.friend/p1-ambiguous.cpp

Source group: `group-005090-0fe4c5b0193b`
Grouped report: `Docs/researches/groups/group-005090-0fe4c5b0193b_research.md`

## `sources/llvm-project/clang/test/CXX/class/class.friend/p1-ambiguous.cpp`
- Purpose: ensures friend declarations for both C-linkage and C++-linkage functions do not create ambiguous declarations.
- Key symbols: forward `foo`, `extern "C" int c_func(foo*)`, `int cpp_func(foo*)`, and private access to `foo::x`.
- Dependencies / role / risks: `expected-no-diagnostics`; useful ABI/linkage-facing friend regression.
