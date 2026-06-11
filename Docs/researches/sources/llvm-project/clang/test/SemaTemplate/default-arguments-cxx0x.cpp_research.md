# Research: sources/llvm-project/clang/test/SemaTemplate/default-arguments-cxx0x.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/default-arguments-cxx0x.cpp`
Purpose: C++11+ regression tests for default template arguments on function templates, constructors, lambdas, and repeated instantiation side effects.

- Configuration: runs under C++11, C++14, C++20; `expected-no-diagnostics`.
- Important symbols: `f0`, `f1`, `tuple`, `bar`, `rdar23810407::f/g`, `use_of_earlier_param::f`, lambda section with templated lambdas and specialized member functions.
- Dependencies: default template argument substitution timing, constexpr/default-arg instantiation, lambda templates in C++14/C++20.
- Integration role: confirms valid uses are accepted and that repeated instantiation of the same default argument does not create ODR/signature problems.
- Risks: the `rdar23810407` case is specifically about accidental double-instantiation of a lambda-type default argument.
- Study notes: the lambda namespace is the modern high-signal portion, especially templated lambda default arguments referencing enclosing template parameters.
