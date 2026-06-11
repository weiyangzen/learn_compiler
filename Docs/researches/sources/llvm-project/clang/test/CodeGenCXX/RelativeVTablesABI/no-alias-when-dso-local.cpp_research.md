# Research: sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/no-alias-when-dso-local.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/no-alias-when-dso-local.cpp`
Purpose: ensures Clang suppresses the `.local` private/hidden backing symbol when the public vtable is already `dso_local` due to hidden visibility. The default-visibility case emits `_ZTV1A.local` plus a public alias, while the hidden case emits only `_ZTV1A`. This is a visibility/linkage policy test; risk is redundant aliasing or illegal private linkage where COMDAT/visibility rules need direct symbol exposure.
