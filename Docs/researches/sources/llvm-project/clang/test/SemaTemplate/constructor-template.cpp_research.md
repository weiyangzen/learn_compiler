# Research: sources/llvm-project/clang/test/SemaTemplate/constructor-template.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/constructor-template.cpp`
Purpose: tests constructor-template overload resolution, copy-constructor interactions, self-by-value rejection, and inherited/default constructor instantiation behavior across pre-C++17 and C++17.

- Configuration: one run in pre-C++17 modes with `verify=expected,precxx17`, one in C++17.
- Important symbols: `X0` through `X6`, `Outer`, `self_by_value::*::A`, and scenarios involving constructor templates taking their own class type by value.
- Dependencies: semantic overload resolution, copy/move ctor synthesis rules, and constructor template constraints from language core.
- Integration role: guards against regressions where constructor templates either suppress valid copy construction or get instantiated illegally/recursively.
- Risks: standard-version-sensitive behavior is central here; pre-C++17 diagnostics differ because copy elision / overload sets differ.
- Study notes: the `self_by_value` namespaces are the high-signal cases for illegal copy constructors hidden inside templates; `DefaultCtorHasDefaultArg` confirms non-dependent constructor default arguments still instantiate.
