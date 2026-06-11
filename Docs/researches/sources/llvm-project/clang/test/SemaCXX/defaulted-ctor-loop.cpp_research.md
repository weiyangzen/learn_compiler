# Research: sources/llvm-project/clang/test/SemaCXX/defaulted-ctor-loop.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/defaulted-ctor-loop.cpp`
Purpose: regression test against infinite recursion while checking a constructor initializer that self-references a field. Symbols are `foo`, `bar(foo&)`, and `foo(): b(b)`. Integration role: protects semantic analysis from nontermination while still diagnosing uninitialized field use; the warning is secondary to the termination guarantee.
