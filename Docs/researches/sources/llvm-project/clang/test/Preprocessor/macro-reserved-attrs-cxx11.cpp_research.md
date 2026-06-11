# Research: sources/llvm-project/clang/test/Preprocessor/macro-reserved-attrs-cxx11.cpp

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/macro-reserved-attrs-cxx11.cpp`
Purpose: regression test for `-Wreserved-attribute-identifier` in C++11 when attribute spellings are used as macro names. Important configuration is the four `RUN:` lines selecting `TEST1`..`TEST4`, which vary object-like vs function-like macros and empty vs string replacements. Dependencies/integration: driven by Clang’s `-verify` harness and the preprocessor’s reserved-identifier checks for standard attributes such as `noreturn`, `deprecated`, `nodiscard`, and `assume`. Risk/study note: coverage is intentionally selective; `assume`, `deprecated`, and `nodiscard` warn for function-like forms in `TEST3/4`, while several other names do not, so this file is good for studying precise standard-reservation policy rather than general “all attrs warn” behavior.
