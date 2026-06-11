# Research: sources/llvm-project/clang/test/SemaTemplate/member-specialization.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/member-specialization.cpp`
Checks explicit specialization of a member function template inside a class template in C++17. `X<T,U>::as<V>()` has a primary template returning `V::error` and an in-class explicit specialization `as<U>()` returning `u`; `f` proves lookup/selection works for `X<int,int>`. Risk is conformance-sensitive because in-class member-template specializations are a narrow area.
