# Research: sources/llvm-project/llvm/lib/BinaryFormat/ELF.cpp

Source group: `group-006264-23e55c3ce52b`
Grouped report: `Docs/researches/groups/group-006264-23e55c3ce52b_research.md`

## `sources/llvm-project/llvm/lib/BinaryFormat/ELF.cpp`
- Purpose: maps between ELF machine/OSABI encodings and human/triple-derived names.
- Important symbols: `convertArchNameToEMachine`, `convertTripleArchTypeToEMachine`, `convertEMachineToArchName`, `convertNameToOSABI`, `convertOSABIToName`.
- Dependencies: `ELF.h`, `StringSwitch`, `Triple::ArchType`.
- Integration role: shared normalization for assemblers, object writers/readers, and CLI tooling that need textual/encoded ELF architecture and OSABI conversions.
- Risks: mapping tables are hand-maintained and asymmetric in places; `convertTripleArchTypeToEMachine` maps `ppc64` to `EM_PPC` rather than `EM_PPC64`; defaults collapse to `EM_NONE`/`none`, so silent fallback is possible.
- Study notes: architecture-name parsing lowercases input first, while reverse mapping sometimes emits mixed-case strings such as `"AArch64"`.
