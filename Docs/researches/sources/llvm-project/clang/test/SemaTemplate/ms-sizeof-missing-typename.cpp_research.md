# Research: sources/llvm-project/clang/test/SemaTemplate/ms-sizeof-missing-typename.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/ms-sizeof-missing-typename.cpp`
MS-compat diagnostic tests for missing `typename` (and sometimes `template`) inside `sizeof` expressions. `type_f/g/h`, `nested_sizeof::Foo`, and `ambiguous_missing_parens::f` check when Clang warns vs errors and how it diagnoses the parse after inserting `typename`. Integration role is parser recovery quality for a common template mistake under MSVC mode.
