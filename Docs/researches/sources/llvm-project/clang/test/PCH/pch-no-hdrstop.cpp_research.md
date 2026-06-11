# Research: sources/llvm-project/clang/test/PCH/pch-no-hdrstop.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/pch-no-hdrstop.cpp`
Purpose: ensures `-pch-through-hdrstop-create` can build a PCH even if no `#pragma hdrstop` appears, but later `-pch-through-hdrstop-use` still requires one in the consuming source. The body mirrors the hdrstop tests without the pragma. Integration role is fallback behavior for “hdrstop mode with no hdrstop encountered”.
