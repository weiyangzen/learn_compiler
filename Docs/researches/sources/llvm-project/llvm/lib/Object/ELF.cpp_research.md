# Research: sources/llvm-project/llvm/lib/Object/ELF.cpp

Source group: `group-006367-709329f314cc`
Grouped report: `Docs/researches/groups/group-006367-709329f314cc_research.md`

## `sources/llvm-project/llvm/lib/Object/ELF.cpp`
- Purpose: format-agnostic ELF utility/implementation layer for relocation names, special section/dynamic-tag names, packed relocation decoding, address mapping, dynamic-section access, and BB address map decoding.
- Important symbols/config: relocation naming via `getELFRelocationTypeName` and `getRISCVVendorRelocationTypeName`; relative relocation lookup `getELFRelativeRelocationType`; packed relocation decoders `decode_relrs`, `decodeCrel`, `android_relas`; dynamic metadata helpers `getDynamicTagAsString`, `dynamicEntries`, `toMappedAddr`; BB address map path uses `ELFBBAddrMapAddressExtractor`, `decodeBBAddrMapImpl`, and `getSectionAndRelocations`.
- Dependencies/integration: pulls in many `.def` relocation/dynamic-tag tables, `BBAddrMap`, `Decompressor`, `DataExtractor`, and ELF template machinery; this is reusable infrastructure under `ELFFile<ELFT>` that higher-level `ELFObjectFile` code consumes.
- Risks/study notes: correctness depends on subtle encoded-format rules, especially `SHT_RELR`, Android packed relocs, CREL, and relocatable BB address maps; note the mixed strategy of hard errors vs warning-handler-based recovery for unsorted PT_LOAD segments and the careful cleanup of partial PGO analysis results on failure.
