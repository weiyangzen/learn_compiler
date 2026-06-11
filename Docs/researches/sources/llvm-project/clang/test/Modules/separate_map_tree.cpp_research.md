# Research: sources/llvm-project/clang/test/Modules/separate_map_tree.cpp

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/separate_map_tree.cpp`
Purpose: verifies private/public header enforcement when module maps and sources live in separate trees. Important includes are `common.h`, `public-in-b.h` and `private-in-c.h` with expected private-header errors, plus visible constants `common`, `b`, `c`, `c_`. Integration role is path-independent access control and decluse behavior.
