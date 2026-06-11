# Research: sources/llvm-project/clang/test/SemaCXX/dllimport-memptr.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/dllimport-memptr.cpp`
Purpose: minimal no-diagnostics check that a member pointer to a `dllimport` method is a valid NTTP. Symbols are `Foo::get_a` and `HasValue<&Foo::get_a>`. Integration role: small ABI-facing sanity test for member-pointer formation with imported methods.
