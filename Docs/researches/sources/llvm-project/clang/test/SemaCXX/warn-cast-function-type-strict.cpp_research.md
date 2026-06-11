# Research: sources/llvm-project/clang/test/SemaCXX/warn-cast-function-type-strict.cpp

Source group: `group-006081-00ee8ed6f967`
Grouped report: `Docs/researches/groups/group-006081-00ee8ed6f967_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-cast-function-type-strict.cpp`
Purpose: tests strict mode for `-Wcast-function-type`, where even varargs/void-function-pointer and enum-underlying-type-adjacent casts can warn. Important symbols are function typedefs `f1`-`f8`, member pointer `mf`, forward enum `E`, `e2func`, and casts in `foo()`. Integration role is diagnostic strictness policy for function-pointer/member-function/block casts. Study note: this file documents the delta from non-strict mode, especially around enums and ellipsis signatures.
