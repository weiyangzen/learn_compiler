# Research: sources/llvm-project/clang/test/SemaCXX/attr-exclude_from_explicit_instantiation.merge_redeclarations.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-exclude_from_explicit_instantiation.merge_redeclarations.cpp`
Purpose: checks redeclaration merging when the exclusion attribute appears on declaration only, definition only, or both. `Foo<T>::func1/2/3` all intentionally fail on `Empty::invalid` when actually instantiated. Integration role is attribute merge correctness across out-of-line definitions.
