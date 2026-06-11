# Research: sources/llvm-project/clang/test/SemaCXX/flexible-array-test.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/flexible-array-test.cpp`
Purpose: exercises GNU flexible array members in C++ and the semantic limits around unions, inheritance, non-trivial element types, and copy/use contexts. Symbols/config: types like `Rec`, `inotify_event`, `X`, `A`/`B`/`C`, `rdar9065507::Storage`, and `FlexNonTrivDtor`; also a template `QMap` to force copying/assignment of flexible-array-containing types. Dependencies/integration: front-end `-verify` test for extension warnings and hard errors such as “not at end”, virtual-base prohibition, and non-trivial destruction. Risks/study: some cases are explicitly undecided (`FIXME`), so this file captures current implementation boundaries rather than a fully settled language model.
