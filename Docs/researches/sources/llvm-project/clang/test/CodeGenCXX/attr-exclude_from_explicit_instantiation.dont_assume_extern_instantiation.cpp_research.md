# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-exclude_from_explicit_instantiation.dont_assume_extern_instantiation.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-exclude_from_explicit_instantiation.dont_assume_extern_instantiation.cpp`
- Purpose: ensures `exclude_from_explicit_instantiation` prevents `extern template` from suppressing definitions for marked members and nested entities.
- Important symbols/config: `Foo<T>` marks non-static/static member functions, a static data member, and a nested class/member function; `extern template struct Foo<int>;` is present, but `use()` must still force emission of all excluded pieces as `linkonce_odr`.
- Dependencies/integration: hits template instantiation policy, ODR emission, static data members, and non-recursive treatment of nested classes.
- Risks: subtle policy test; regressions would manifest as missing symbols rather than wrong runtime behavior. Study note: excluded members are treated as outside the extern-template suppression set.
