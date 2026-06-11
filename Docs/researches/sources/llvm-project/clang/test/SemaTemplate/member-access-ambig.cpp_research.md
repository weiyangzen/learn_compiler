# Research: sources/llvm-project/clang/test/SemaTemplate/member-access-ambig.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/member-access-ambig.cpp`
Exercises ambiguous/incorrect member access in templates, especially around dependent bases and member pointers. `X::g` intentionally misparses `m.f<int>()`, `PR11134` covers `using Base::member` conflicting with a local member, and `AddrOfMember::S<T>::f` distinguishes normal member vs static member address formation. Study note: integration role is mostly recovery/diagnostic quality around template-dependent member access ambiguities.
