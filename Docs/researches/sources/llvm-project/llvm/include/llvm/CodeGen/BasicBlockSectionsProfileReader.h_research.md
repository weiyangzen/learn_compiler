# Research: sources/llvm-project/llvm/include/llvm/CodeGen/BasicBlockSectionsProfileReader.h

Source group: `group-006168-ec7fd2703b6a`
Grouped report: `Docs/researches/groups/group-006168-ec7fd2703b6a_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/BasicBlockSectionsProfileReader.h`
- Purpose: parses versioned basic-block-sections optimization profiles and exposes cluster, clone, CFG, and prefetch metadata.
- Important symbols: `BBClusterInfo`, `CFGProfile`, `FunctionOptimizationProfile`; `BasicBlockSectionsProfileReader` query APIs (`isFunctionHot`, cluster/clone accessors, edge counts, CFG/prefetch getters); parsing helpers `parseUniqueBBID`, `ReadV0Profile`, `ReadV1Profile`; analysis and legacy wrapper pass types.
- Dependencies/integration: uses `MemoryBuffer`, line iteration, `UniqueBBID`, target machine, module initialization, and can serve both legacy and new pass managers.
- Risks/study notes: parser tracks alias names and debug-info filenames, so name resolution is part of correctness; profile parsing emits line-specific `StringError`s; versioned format support is explicit, which is important when studying producer/consumer compatibility.
