# Research: sources/llvm-project/clang/test/PCH/remap-file-from-pch.cpp.remap.h

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/remap-file-from-pch.cpp.remap.h`
Remapped alternative header with the same `STR` macro spelling but an added `int zool;`. The companion test proves this added declaration does not become visible through an already-built PCH. Study note: it exists to demonstrate override detection, not successful substitution.
