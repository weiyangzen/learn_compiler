# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-exception-spec-cxx11.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-exception-spec-cxx11.cpp`
Purpose: major C++11 noexcept/dynamic-exception-spec instantiation suite covering deferred instantiation, recursive exception specs, ambiguity, virtual override checking, lambdas, and local declarations. Key symbols include `f1`, `A<T>::B<U>::f`, `S<N>::recurse`, `dr1330_example::*`, `core_19754_example::*`, `pr9485::*`, `Derived<T>::f/g`, `PR12763`, `Variadic::*`, and `NondefDecls::f1`; integration is exception-spec instantiation timing, with high risk in recursion and availability queries.
