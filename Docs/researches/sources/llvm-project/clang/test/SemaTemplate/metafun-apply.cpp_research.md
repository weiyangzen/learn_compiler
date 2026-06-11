# Research: sources/llvm-project/clang/test/SemaTemplate/metafun-apply.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/metafun-apply.cpp`
Classic metaprogramming regression for dependent nested template lookup via `MetaFun::template apply<T>::type`. `add_pointer`, `add_reference`, and `bogus` distinguish successful substitution, invalid reference formation for `void`, and misuse where `apply` is not a template. Integration role is ensuring the `template` disambiguator and nested-type extraction diagnose correctly at instantiation sites.
