# Research: sources/llvm-project/clang/test/Preprocessor/macro-reserved.cpp

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/macro-reserved.cpp`
Purpose: C++98 counterpart to `macro-reserved.c`, checking reserved macro names, builtin macros, and allowlisted keyword macro definitions. Important symbols mirror the C test but include `__cplusplus` undefinition as a builtin-macro warning in C++. Integration role: validates C++ preprocessor diagnostics under `-pedantic -verify -std=c++98`. Study note: after enabling `-Wreserved-macro-identifier`, `X__Y` also warns on definition, unlike earlier unwarned setup, showing the distinction between baseline pedantic diagnostics and the extra warning group.
