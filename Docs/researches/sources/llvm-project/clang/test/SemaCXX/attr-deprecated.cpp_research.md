# Research: sources/llvm-project/clang/test/SemaCXX/attr-deprecated.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-deprecated.cpp`
Purpose: comprehensive deprecated-usage warning suite across members, overrides, overloads, operators, conversion functions, enums/enumerators, `operator new/delete`, typedef-applied deprecation, and template `using typename`. Important symbols are namespaces `test1`..`test8` plus classes `A`..`D`. Integration role is deprecated attribute propagation and overload/member lookup diagnostics; this is a primary regression net for deprecation behavior.
