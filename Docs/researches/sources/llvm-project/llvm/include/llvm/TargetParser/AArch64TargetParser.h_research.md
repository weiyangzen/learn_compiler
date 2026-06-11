# Research: sources/llvm-project/llvm/include/llvm/TargetParser/AArch64TargetParser.h

Source group: `group-006241-73099d2061d8`
Grouped report: `Docs/researches/groups/group-006241-73099d2061d8_research.md`

## `sources/llvm-project/llvm/include/llvm/TargetParser/AArch64TargetParser.h`
- Purpose: public parser/model API for AArch64 architectures, CPUs, extensions, and FMV metadata.
- Important symbols: `ArchExtKind` from generated defs, `ExtensionInfo`, `FMVInfo`, `ExtensionDependency`, `ArchInfo`, `CpuInfo`, `ExtensionSet`, plus parsing/query APIs like `parseArch`, `parseCpu`, `parseArchExtension`, `parseFMVExtension`, `getFMVPriority`, `getCpuSupportsMask`.
- Dependencies: generated `AArch64TargetParserDef.inc`, feature/priority enums from the `.inc` files, `Bitset`, `VersionTuple`, `SubtargetFeature`, `Triple`, and LLVM string containers.
- Integration role: converts user-facing names (`-march`, `-mcpu`, `+feature`, FMV strings) into structured architecture/extension sets and then into LLVM `+foo`/`-foo` feature lists.
- Risks/study notes: `ArchInfo::implies` encodes a nontrivial AArch64 version lattice, especially v9-to-v8 correspondence. `ExtensionSet` tracks both `Enabled` and `Touched`, meaning emitted LLVM feature lists are intentionally minimized to modified/default-relevant features. Many definitions are generated elsewhere, so this header is the API surface, not the data source.
