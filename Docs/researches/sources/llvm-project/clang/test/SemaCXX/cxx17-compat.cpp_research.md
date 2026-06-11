# Research: sources/llvm-project/clang/test/SemaCXX/cxx17-compat.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx17-compat.cpp`
Purpose: compatibility diagnostics for C++20 features when compiling as C++17 or warning for pre-C++20 incompatibility in later modes. Important symbols: pointer-to-member call on rvalue, `[=, this]`, bit-field default initializers, default-constructed/copy-assigned lambdas, range-for init statements, `virtual constexpr`, static/thread_local structured bindings, defaulted comparisons, NTTP class types, and alias-template CTAD. Dependencies are standard-version feature gating and warning policy. Integration role: documents exactly which C++20 features Clang treats as extensions vs incompatibilities. Study note: this file mixes warnings and hard parser/semantic errors where C++17 grammar fundamentally cannot express the later feature.
