# Research: sources/llvm-project/clang/test/Modules/linkage-merge.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/linkage-merge.cpp`
Purpose/role: tests merging of declarations with conflicting linkage / signatures across modules and local source. Important symbols/configuration: includes `linkage-merge-bar.h`, declares `static int f(int); int f(int);`, then conflicts `static void g(int);` with an earlier declaration from input headers. Dependencies/integration: `%S/Inputs/linkage-merge-foo.h` supplies the previous declaration noted in diagnostics. Risks/study notes: exercises redeclaration merging and overload rules after import.
