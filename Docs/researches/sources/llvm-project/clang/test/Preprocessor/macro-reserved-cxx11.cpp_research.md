# Research: sources/llvm-project/clang/test/Preprocessor/macro-reserved-cxx11.cpp

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/macro-reserved-cxx11.cpp`
Purpose: verifies keyword-hiding diagnostics for macro names in C++11/C++14 pedantic mode. Key symbols are `for`, `final`, and `override`; only `for`, `final`, and `override` are defined, with warnings expected for all three. Integration role: exercises preprocessor keyword reservation in C++ modes via `%clang_cc1 -verify`. Study note: `final`/`override` are contextual keywords in older dialect boundaries, so this test is specifically about Clang’s treatment in C++11+ preprocessor space.
