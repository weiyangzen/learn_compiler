# Research: sources/llvm-project/clang/test/Preprocessor/miopt-peek-restore-header-guard.cpp

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/miopt-peek-restore-header-guard.cpp`
Purpose: regression test for MIOpt/header-guard state corruption when the lexer peeks ahead before lexing, particularly in C++20 module mode. Important symbols are mismatched `GOOD_GUARD` / `BAD_GUARD`. Integration role: `-Wheader-guard -verify` checks Clang still diagnoses the mismatch after `peekNextPPToken()` save/restore. Study note: this is implementation-specific state-management coverage.
