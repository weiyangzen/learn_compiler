# Research: sources/llvm-project/clang/test/CodeGenCXX/constexpr-late-instantiation.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/constexpr-late-instantiation.cpp`
Simple regression that a constexpr function template defined after use is still instantiated when called from `main`. Key symbol is `foo<T>`; integration is deferred template instantiation, with missed instantiation leading to link errors.
