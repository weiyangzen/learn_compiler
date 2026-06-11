# Research: sources/llvm-project/clang/test/Analysis/inlining/inline-defensive-checks.cpp

Source group: `group-005041-5a5a3e3c43a4`
Grouped report: `Docs/researches/groups/group-005041-5a5a3e3c43a4_research.md`

## `sources/llvm-project/clang/test/Analysis/inlining/inline-defensive-checks.cpp`
Purpose: C++ defensive-check propagation tests for setters, constructors, references to fields, `nonnull`-style contracts, and cleanup-wrapped dereference expressions. Important symbols are `X::setP/subtest1/subtest2`, `radar13224271_callee`, `Foo(int *p)`, `testRefToField`, and `get_deref_expr_with_cleanups::get_conjured`. Dependency is the core checker only. Study note: successful `expected-no-diagnostics` here means analyzer state learned from trivial checks is carried through member calls, constructors, and temporary-cleanup sites.
