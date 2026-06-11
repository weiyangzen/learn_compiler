# Research: sources/llvm-project/clang/test/Modules/tag-injection.cpp

Source group: `group-005841-138995ee7dca`
Grouped report: `Docs/researches/groups/group-005841-138995ee7dca_research.md`

## `sources/llvm-project/clang/test/Modules/tag-injection.cpp`
- Purpose: C++ analogue of tag injection behavior, checking that a declaration can become visible via use while the definition remains hidden.
- Important symbols/configuration: `using ::tm;`, virtual member declarations taking `struct X*`, override in `N::B`, and failing object definition `X x`.
- Dependencies/integration: generated module `X` has separate `a.h` (`struct tm;`) and `b.h` (`struct X {}; void foo(struct tm*);`); test runs both with and without local submodule visibility.
- Risks/study notes: good example of C++ name injection through type use in declarations; the visible declaration of `X` is insufficient for instantiation/storage.
