# Research: sources/llvm-project/llvm/include/llvm/CGData/CodeGenData.h

Source group: `group-006168-ec7fd2703b6a`
Grouped report: `Docs/researches/groups/group-006168-ec7fd2703b6a_research.md`

## `sources/llvm-project/llvm/include/llvm/CGData/CodeGenData.h`
- Purpose: central declarations for codegen-data infrastructure: section naming, error model, singleton published state, two-round codegen helpers, and indexed file header format.
- Important symbols: `CGDataSectKind` generated from `.inc`; `getCodeGenDataSectionName`; bitmask enum `CGDataKind`; `CGDataError`; singleton `CodeGenData` with published `OutlinedHashTree` and `StableFunctionMap`; `cgdata::StreamCacheData`, `saveModuleForTwoRounds`, `loadModuleForTwoRounds`, `mergeCodeGenData`; `IndexedCGData::{Magic, CGDataVersion, Header}`.
- Dependencies/integration: pulls in bitcode, object-file reading, caching, target triples, and the outlined/stable-function record types; sits between backend codegen and host-side merge/read/write tooling.
- Risks/study notes: global singleton is thread-safe for creation via `once_flag` but represents mutable process-global state; publishing read data disables `EmitCGData`; indexed format versioning is explicit and currently tied to `CG_DATA_INDEX_VERSION`.
