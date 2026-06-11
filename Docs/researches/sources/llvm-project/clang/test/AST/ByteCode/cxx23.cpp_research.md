# Research: sources/llvm-project/clang/test/AST/ByteCode/cxx23.cpp

Source group: `group-005012-7bdeffaf028c`
Grouped report: `Docs/researches/groups/group-005012-7bdeffaf028c_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/cxx23.cpp`
C++20-vs-C++23 differential test driven by four RUN lines and mixed verify prefixes (`all20`, `all23`, `expected20`, etc.). It focuses on newly constexpr-permitted constructs such as static/thread-local locals in constexpr functions, static lambdas/operators, `goto`/labels in constexpr, explicit object parameters, C++23 virtual-base restrictions, pack indexing extension warnings, void* cast rules, volatile writes/reads, union active-member lifetime intrinsics (`__builtin_is_within_lifetime`), conditional inactive temporaries, and unknown parameter use in `static_assert`; integration-wise it checks both semantic changes across standards and parity between interpreters, with risk in version-gated diagnostics and duplicated namespaces (`VoidCast` appears twice).
