# Research: sources/llvm-project/llvm/include/llvm/MC/MCObjectFileInfo.h

Source group: `group-006221-b5227fef6892`
Grouped report: `Docs/researches/groups/group-006221-b5227fef6892_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCObjectFileInfo.h`
- Purpose and key symbols: per-target registry of canonical sections and object-format capabilities. It stores pointers for text/data/BSS, DWARF/Fission, TLS, compact unwind, SFrame, pseudo probes, Mach-O/COFF/ELF/XCOFF/GOFF/Wasm/SPIR-V/DXContainer-specific sections, plus object-format init routines.
- Integration, risks, study notes: almost every assembler/object emission path queries this class for “where should this go?”. The main risk is sheer surface area: section selection is format- and target-dependent, and many sections are lazily or optionally populated, so callers must tolerate null where a format lacks that concept.
