# Research: sources/llvm-project/clang/test/Modules/use-after-free-2.c

Source group: `group-005841-138995ee7dca`
Grouped report: `Docs/researches/groups/group-005841-138995ee7dca_research.md`

## `sources/llvm-project/clang/test/Modules/use-after-free-2.c`
- Purpose: stress test for module-map/header ownership bookkeeping, likely around lifetime management, with many textual headers and chained PCM dependencies.
- Important symbols/configuration: synthetic module `A` owns `A.h` plus 46 textual headers, `B` includes `A.h`, and `C` includes all textual `Axx.h` files plus `B.h`; builds use `-fno-modules-prune-non-affecting-module-map-files`.
- Dependencies/integration: fully self-contained via `split-file`; `C.pcm` imports `B.pcm`, which imports `A.pcm`.
- Risks/study notes: no source-level semantic checks here; the value is in forcing Clang through a large deserialization graph that previously risked use-after-free or stale-file metadata issues.
