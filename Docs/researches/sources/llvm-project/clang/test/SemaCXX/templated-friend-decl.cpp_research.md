# Research: sources/llvm-project/clang/test/SemaCXX/templated-friend-decl.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/templated-friend-decl.cpp`
Purpose: verifies templated friend declarations for nested class templates are not eagerly instantiated. Important symbols: `Foo<T>::Bar<U>` and `template <typename U> friend struct Bar;`. Dependencies/integration: compile-only check guarding PR5848 behavior when instantiating `Foo<int>`. Risks/study notes: the comment explicitly says the fix is incomplete; the current guarantee is “parses without instantiating”.
