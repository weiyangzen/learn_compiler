# Research: sources/llvm-project/clang/test/Preprocessor/missing-system-header.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/missing-system-header.c`
Purpose: front-end test for an include chain where a system header itself includes a missing file. Important dependency is `missing-system-header.h`. Integration role: verifies the error from the missing nested include still appears under `-fsyntax-only -verify`. Study note: the real behavior lives in the header’s `#pragma clang system_header`.
