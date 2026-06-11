# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/MachO.h

Source group: `group-006192-45a0cc750acb`
Grouped report: `Docs/researches/groups/group-006192-45a0cc750acb_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/MachO.h`
- Purpose: Mach-O-specific loading/validation helpers plus interface extraction and archive-force-loading support.
- Important symbols: `checkMachORelocatableObject`, `loadMachOLinkableFile`, `loadLinkableSliceFromMachOUniversalBinary`, `getMachOSliceRangeForTriple`, `ForceLoadMachOArchiveMembers`, fallback-arch helpers, and `getDylibInterface*`.
- Dependencies / integration: bridges ORC generic loading with Mach-O archives, universal binaries, dylibs, and TAPI files. Used by static/dynamic library support and Mach-O platform features.
- Risks / study notes: CPU fallback matching is configurable, which can materially change slice selection. Object verification is explicit, archive-member verification is contextual.
