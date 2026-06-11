# Research: sources/llvm-project/clang/test/Preprocessor/has_attribute.cpp

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/has_attribute.cpp`
Purpose: comprehensive C++ feature-test coverage for `__has_cpp_attribute` and `__has_declspec_attribute`, including scoped names, vendor namespaces, standard attributes, ABI-specific `no_unique_address`, and macro-expanded arguments. Important symbols/configuration: `CXX11(x)`, `DECLSPEC(x)`, `_Clang`, `gnu`, `msvc`, standard attribute year values. Dependencies: C++ attribute tables, target ABI, MS compatibility. Integration role: user-visible attribute probing contract for metaprogramming libraries. Risks: standard-attribute year values and ABI-conditioned support can change with implementation work. Study notes: `WINDOWS` vs `ITANIUM` differences for `no_unique_address` are the most integration-relevant.
