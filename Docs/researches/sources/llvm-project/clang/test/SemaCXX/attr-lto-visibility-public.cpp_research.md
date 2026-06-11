# Research: sources/llvm-project/clang/test/SemaCXX/attr-lto-visibility-public.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-lto-visibility-public.cpp`
Purpose: validates that `[[clang::lto_visibility_public]]` applies only to structs/unions/classes and takes no arguments. `s1` and `s2` show valid/invalid record usage; variables, typedefs, and functions are rejected or warned. Integration role is attribute target filtering.
