# Research: sources/llvm-project/clang/test/SemaTemplate/member-function-template.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/member-function-template.cpp`
Positive/negative coverage for member function templates, overload resolution, taking addresses of specializations, incomplete-type access through `->`, and TT-parameter member templates. Symbols are `X::f0/f1`, `Functor::operator()`, `X1<T>::get<U>`, and nested namespaces `TTP` / `PR7387`. Integration role is ensuring member-template overload selection and pointer-to-member formation behave the same through direct call and address-taking contexts.
