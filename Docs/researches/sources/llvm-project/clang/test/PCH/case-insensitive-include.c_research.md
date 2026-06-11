# Research: sources/llvm-project/clang/test/PCH/case-insensitive-include.c

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/case-insensitive-include.c`
Purpose: regression for PCH validity when a header is included with different case spellings on a case-insensitive filesystem, even after inode changes. Important config is copying/touching the header and including both `"case-insensitive-include.h"` and `"Case-Insensitive-Include.h"`. Dependencies/integration: file identity tracking, include canonicalization, and PCH validation. Risk/study note: only relevant on matching filesystems, hence `REQUIRES`.
