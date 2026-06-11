# Research: sources/llvm-project/clang/test/SemaCXX/pseudo-destructors.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/pseudo-destructors.cpp`
Sema regression test for pseudo-destructor parsing, lookup, and type checking under `-std=c++11` with `-verify`. Important symbols are `cv_test`, `AliasTemplate`, `TwoPhaseLookup::*`, and the many `expected-error` sites covering destructor name lookup, scalar vs non-scalar destruction, alias templates, pointer-vs-dot access, and dependent lookup. It integrates with Clang’s destructor-expression and two-phase lookup logic; risk areas are duplicate cases, dependent names, and extension-sensitive diagnostics around template / pseudo-destructor syntax.
