# Research: sources/llvm-project/clang/test/PCH/pch-hdrstop-err.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/pch-hdrstop-err.cpp`
Purpose: checks the failure mode for `#pragma hdrstop`-based PCH consumption when the consuming source never encounters `hdrstop`. Dependencies are `Inputs/pch-through1.h` and `Inputs/pch-through2.h`; the test builds a hdrstop PCH from this file but consumes it against the same file without the pragma taking effect early enough. Integration role is MS-style partial-PCH state machine correctness.
