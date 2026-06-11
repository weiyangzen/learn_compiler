# Research: sources/llvm-project/clang/test/Analysis/scan-build/Inputs/multidirectory_project/directory2/file2.c

Source group: `group-005045-4f4465489b93`
Grouped report: `Docs/researches/groups/group-005045-4f4465489b93_research.md`

## `sources/llvm-project/clang/test/Analysis/scan-build/Inputs/multidirectory_project/directory2/file2.c`
Purpose: companion file for the multi-directory scan-build fixture, contributing a second null-dereference bug in a different subdirectory.

Important symbols/configuration: `function2` mirrors `function1` with `if (!o) *o = 7;`. There is no `main()`, reinforcing that this file is just another TU for report collection.

Dependencies/integration role: used with `directory1/file1.c` to test cross-directory indexing/report generation. It helps ensure scan-build does not collapse unrelated file-path contexts.

Risks/study notes: diagnostic content is trivial; the file path is the meaningful part.
