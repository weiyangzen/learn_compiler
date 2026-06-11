# Research: sources/llvm-project/clang/test/SemaCXX/cxx1y-init-captures.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx1y-init-captures.cpp`
Purpose: validates C++14 init-capture semantics, including pack-expansion inside captures, ODR-use through init-captures, nested lambdas, undeclared identifiers, mutability, and copy-evasion behavior. Important symbols: variadic capture examples in `g(T&... t)`, `odr_use_within_init_capture*`, `N3922`, and `copy_evasion::A`. Dependencies are lambda capture transformation, pack handling, C++17 guaranteed copy elision differences, and template instantiation timing. Integration role: ensures init-capture variables behave like closure members with correct capture propagation into nested lambdas. Study note: this file is especially helpful for distinguishing capture of the original local variable from capture of the init-capture itself (`k`, `j`, etc.).
