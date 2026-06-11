# Research: sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/Targets/RuntimeDyldMachOARM.h

Source group: `group-006339-620cba4c5685`
Grouped report: `Docs/researches/groups/group-006339-620cba4c5685_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/Targets/RuntimeDyldMachOARM.h`
- Purpose: Mach-O/ARM target implementation supporting ARM and Thumb symbol flags, branch stubs, thumb/arm sectdiff forms, and indirect symbol pointer section finalization.
- Important symbols/configuration: `getJITSymbolFlags`, `modifyAddressBasedOnFlags`, `isAddrTargetThumb`, `decodeAddend`, `processBranchRelocation`, `processHALFSECTDIFFRelocation`, `finalizeSection`.
- Dependencies: `RuntimeDyldMachO`, Mach-O ARM relocation enums, `ARMJITSymbolFlags`, global symbol table state, section/object helpers.
- Integration role: handles ARM-specific relocation parsing, creates literal-load stubs for `BR24` / `THUMB_RELOC_BR22`, and fills Mach-O special sections like `__nl_symbol_ptr`.
- Risks: several relocation kinds are explicitly unimplemented. Thumb-vs-ARM correctness depends on flags being preserved through symbol ingestion and relocation target discovery. Branch handling mixes direct resolution with stub synthesis, which is sensitive to PC-bias rules.
- Study notes: this file shows how LLVM models ISA mode as symbol metadata rather than separate symbol classes. `processHALFSECTDIFFRelocation` is a dense but useful example of reconstructing split immediates from paired relocations.
