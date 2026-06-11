# Research: sources/llvm-project/clang/test/ExtractAPI/known_files_only.c

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/known_files_only.c`
Ensures `-extract-api` emits only symbols from explicitly provided files, not from included headers. `input1.h` includes `input2.h`, but `FileCheck` asserts `input2.h` never appears in output, so macros, globals, functions, and structs from the included file are intentionally excluded. Risk: behavior is source-selection policy, not semantic reachability; changes here affect API boundary definition.
