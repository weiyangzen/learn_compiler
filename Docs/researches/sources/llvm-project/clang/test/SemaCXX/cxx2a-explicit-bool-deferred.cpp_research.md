# Research: sources/llvm-project/clang/test/SemaCXX/cxx2a-explicit-bool-deferred.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-explicit-bool-deferred.cpp`
Purpose: regression test that `explicit(bool)` expressions in constrained constructors are instantiated only when needed. Important symbols are `same_as`, `do_not_instantiate`, and `T` with `explicit(do_not_instantiate<X>())`. Integration role is deferred-instantiation correctness; risk is premature template instantiation during overload set formation.
