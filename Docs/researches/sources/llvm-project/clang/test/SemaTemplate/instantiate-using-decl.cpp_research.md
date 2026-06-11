# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-using-decl.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-using-decl.cpp`
Large regression suite for template instantiation of `using` declarations across inheritance, overload resolution, static contexts, and language modes. Symbols include `using A<T>::f`, `using Base2::Visit`, `using Base<Scalar>::field/method`, unresolved member/template lookups, and multiple namespaces for specific PRs; dependencies are C++98/C++11 mode splits and `-verify`. Integration role is broad semantic coverage for bringing base members into dependent derived scopes; main risk is very brittle notes/errors because overload sets and lookup categories are sensitive to Sema refactors.
