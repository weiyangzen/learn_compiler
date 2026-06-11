# Research: sources/llvm-project/clang/test/SemaTemplate/qualified-id.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/qualified-id.cpp`
Small suite for qualified-ids in template contexts. It covers qualified dependent types in parameters (`a::C<T>`), access to namespace/class members through qualification, using-directive exposed functions (`detail::f`), and an invalid nested-name-specifier on a forward declaration within `Outer2`. Integration role is parser/Sema correctness for qualified names inside and around templates.
