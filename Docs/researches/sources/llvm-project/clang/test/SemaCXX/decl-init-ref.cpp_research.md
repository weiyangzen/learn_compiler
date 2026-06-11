# Research: sources/llvm-project/clang/test/SemaCXX/decl-init-ref.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/decl-init-ref.cpp`
- Purpose: tests tricky reference initialization failures, especially ambiguous user conversions, array reference binding, and incomplete-type defaults.
- Important symbols: multiply-convertible `B : BASE, BASE1`, aggregate members `A(&x)[1]`, self-referential aggregate init in `PR16502`, incomplete `String` default argument.
- Dependencies/configuration: C++11, `-Wno-uninitialized`.
- Integration role: Sema coverage for reference binding rules and ambiguity diagnostics in aggregate and default-argument contexts.
- Risks/study notes: good study anchors are ambiguous conversion to `A`, non-const lvalue ref binding to initializer-list temporary, and incomplete-type binding diagnostics.
