# Research: sources/llvm-project/clang/test/SemaCXX/cxx11-compat.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx11-compat.cpp`
Purpose: compatibility-warning test across pre-C++11 and post-C++11 modes. Important symbols include explicit-instantiation placement checks, narrowing warnings in aggregate init, UDL-suffix tokenization via macros, variadic templates/fold expressions, generic lambdas, deduced return types, and `operator auto`. Dependencies are `-Wc++11-compat-pedantic` and dialect-dependent parsing/diagnostics. Integration role: ensures Clang warns when newer constructs would change meaning or become ill-formed across standards. Study note: this file is diagnostic-policy heavy; many lines are legal in one mode and only exist to test warning text in another.
