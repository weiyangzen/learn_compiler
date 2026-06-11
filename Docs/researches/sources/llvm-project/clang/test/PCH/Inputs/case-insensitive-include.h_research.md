# Research: sources/llvm-project/clang/test/PCH/Inputs/case-insensitive-include.h

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/Inputs/case-insensitive-include.h`
Purpose: simple include target for case-insensitive filesystem PCH validation. Important symbol is `struct S { int x; };` behind `#pragma once`. Dependencies/integration: header identity/inode tracking across differently cased include spellings. Risk/study note: behavior is filesystem-dependent, hence the explicit test requirement.
