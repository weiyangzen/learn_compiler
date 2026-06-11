# Research: sources/llvm-project/clang/test/PCH/pragma-once.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/pragma-once.c`
Purpose: confirms `#pragma once` semantics still suppress duplicate inclusion when the guarded header comes from a PCH. The source includes `Inputs/pragma-once.h` twice and should compile cleanly. Risk is the once-guard cache not recognizing a header already represented by a PCH.
