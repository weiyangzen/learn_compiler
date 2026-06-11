# Research: sources/llvm-project/clang/test/SemaCXX/copy-constructor-error.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/copy-constructor-error.cpp`
Purpose: verifies classification diagnostics for malformed copy constructors and accidentally-default constructors created by default arguments on out-of-line definitions. Important cases are `S(S)`, `foo::foo(foo&, int = 0)`, and the PR6064/PR10618 regressions. Integration role is constructor semantic reclassification after parsing the full definition.
