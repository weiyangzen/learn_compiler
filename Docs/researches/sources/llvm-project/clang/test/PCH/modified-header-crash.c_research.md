# Research: sources/llvm-project/clang/test/PCH/modified-header-crash.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/modified-header-crash.c`
Purpose: regression test for “modified header after PCH build” handling, specifically “diagnose, don’t crash”. It includes a PCH built from `modified-header-crash.h`, mutates the original header, and then references `foo` so use-time validation must notice the mismatch. Dependency is the companion header; risk is stale source-manager state around invalidated PCH inputs.
