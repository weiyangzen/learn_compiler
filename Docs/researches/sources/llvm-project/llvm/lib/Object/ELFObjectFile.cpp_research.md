# Research: sources/llvm-project/llvm/lib/Object/ELFObjectFile.cpp

Source group: `group-006367-709329f314cc`
Grouped report: `Docs/researches/groups/group-006367-709329f314cc_research.md`

## `sources/llvm-project/llvm/lib/Object/ELFObjectFile.cpp`
- Purpose: bridges templated `ELFFile` parsing into concrete `ObjectFile` instances and derives target-facing metadata such as subtarget features, CPU names, PLT entries, dynsym version info, and BB address maps.
- Important symbols/config: object construction in `createELFObjectFile`; architecture feature derivation via `getMIPSFeatures`, `getARMFeatures`, `getHexagonFeatures`, `getRISCVFeatures`, `getLoongArchFeatures`; CPU-name logic in `tryGetCPUName`, `getAMDGPUCPUName`, `getNVPTXCPUName`; ARM triple refinement in `setARMSubArch`; PLT discovery in `getPltEntries`; dynsym/BB-addr-map readers `readDynsymVersionsImpl` and `readBBAddrMapImpl`.
- Dependencies/integration: depends on attribute parsers, `RISCVISAInfo`, `TargetRegistry`, `MCInstrAnalysis`, templated `ELFFile`, and LLVM `Triple`/`SubtargetFeatures`; this is the main policy layer that turns raw ELF metadata into target semantics for tools.
- Risks/study notes: feature extraction is architecture-specific and mixes platform flags with build attributes, so bad or missing attributes can silently degrade capability detection; PLT recovery is heuristic and target-limited; readers often consume noncritical errors for compatibility, but some malformed attribute values still hard-fail.
