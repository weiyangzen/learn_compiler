# Research: sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMMachObjectWriter.cpp

Source group: `group-006489-2afecae6cba2`
Grouped report: `Docs/researches/groups/group-006489-2afecae6cba2_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMMachObjectWriter.cpp`
- Purpose: Mach-O ARM object-writer backend that converts ARM fixups into Mach-O relocation entries, including scattered relocations and ARM-specific pair relocations.
- Core class: `ARMMachObjectWriter : MCMachObjectTargetWriter`, with `recordRelocation` as the main dispatch, assisted by `recordARMScatteredRelocation`, `recordARMScatteredHalfRelocation`, and `requiresExternRelocation`.
- Important mapping: `getARMFixupKindMachOInfo` translates `FK_*` and `ARM::fixup_*` kinds into Mach-O relocation types/sizes, განსაკუთრებით for BR24/Thumb BR22 and MOVW/MOVT half relocations.
- Dependencies: ARM fixup kinds, Mach-O format constants, assembler/symbol/object-streamer infrastructure, and thumb-function tracking in the assembler.
- Integration role: final ARM Mach-O relocation encoding stage. It consumes fixup kinds emitted by `ARMMCCodeEmitter` and produces relocation records that linkers understand.
- Notable behavior: handles section-difference/scattered relocations, MOVW/MOVT PAIR relocations, Thumb-function bit adjustments, and branch-island forcing via external relocations when local branch reach is insufficient.
- Risks: relocation correctness depends on delicate fixup-kind semantics, PC biases, and Thumb low-bit conventions. Unsupported fixup kinds error out here, so code-emitter/object-writer drift is dangerous. Many paths assume symbols in subtraction expressions are defined in fragments.
- Study notes: trace `recordRelocation` first. The half-relocation logic is the most ARM/Mach-O-specific piece, especially the overloaded `r_length` encoding for ARM/Thumb and MOVW/MOVT halves.
