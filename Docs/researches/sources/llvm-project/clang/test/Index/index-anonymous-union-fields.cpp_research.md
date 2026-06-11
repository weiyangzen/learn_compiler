# Research: sources/llvm-project/clang/test/Index/index-anonymous-union-fields.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/index-anonymous-union-fields.cpp`
Indexes an anonymous-union member promoted into the containing struct. `struct X { union { void *a; }; };` is checked with `-index-file` to ensure `a` is emitted as a field declaration. Study note: anonymous aggregate promotion is the behavior under test.
