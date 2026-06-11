# Research: sources/llvm-project/llvm/lib/CGData/CodeGenData.cpp

Source group: `group-006268-2def6c5f0b20`
Grouped report: `Docs/researches/groups/group-006268-2def6c5f0b20_research.md`

## `sources/llvm-project/llvm/lib/CGData/CodeGenData.cpp`
Defines the top-level CGData runtime: hidden CLI switches for emitting/consuming codegen data, error-category plumbing (`CGDataError`), generated section-name tables from `CodeGenData.inc`, the singleton `CodeGenData::getInstance`, indexed header parsing, two-round ThinLTO helpers, and `mergeCodeGenData` for merging object-file sections into global `OutlinedHashTree`/`StableFunctionMap` state. Dependencies span bitcode I/O, object-file parsing, VFS, caching, and the record readers; integration is “global process state for profile-like codegen metadata”. Risks/study notes: the singleton is global mutable state, parse errors on `-codegen-data-use-path` only warn and fall back, and names like `ObjFiles`/`IRFiles` are misleading here because helpers treat them as in-memory buffers, not filesystem paths.
