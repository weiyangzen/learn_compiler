# Research: sources/llvm-project/clang/test/SemaCXX/deprecated-copy-with-dtor.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/deprecated-copy-with-dtor.cpp`
Purpose: warns when implicit copy construction is deprecated because of a user-declared destructor, here defaulted. Symbols are class `A` and copy use in `test()`. Integration role: pins the `-Wdeprecated-copy-dtor` / `-Wdeprecated-copy-with-dtor` family behavior; risk is warning trigger timing.
