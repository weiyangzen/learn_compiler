# Research: sources/llvm-project/clang/test/Driver/cl-eh.cpp

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/cl-eh.cpp`
- Purpose: validates `/EH` parsing and exception flag emission.
- Key coverage: `/EHsc`, `/EHs-c-`, `/EHs- /EHc-`, `/EHs`, `/EHsa`, `/EHa /EHc`, and invalid `/EHinvalid`.
- Dependencies/integration: `%clang_cl /c -###`.
- Risks/study notes: order-dependent combinations matter; the file documents those precedence rules.
