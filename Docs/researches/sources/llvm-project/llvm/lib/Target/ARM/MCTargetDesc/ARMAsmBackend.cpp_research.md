# Research: sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMAsmBackend.cpp

Source group: `group-006488-1644c502fdcb`
Grouped report: `Docs/researches/groups/group-006488-1644c502fdcb_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMAsmBackend.cpp`
- Purpose: core ARM `MCAsmBackend` implementation for fixup classification, relaxation, fixup encoding, NOP emission, Darwin compact-unwind synthesis, and target-format backend creation.
- Important symbols: `ARMAsmBackend::getFixupKindInfo` defines LE/BE metadata tables for every ARM target fixup; `adjustFixupValue` is the main ABI-sensitive encoder for branches, movw/movt, Thumb immediates, PC-relative loads, Branch Future/MVE loop fixups, and TLS-call exceptions; `applyFixup` masks encoded bits into fragment bytes after optional relocation emission.
- Relaxation logic: `getRelaxedOpcode`, `mayNeedRelaxation`, `reasonForFixupRelaxation`, `fixupNeedsRelaxationAdvanced`, and `relaxInstruction` collectively widen Thumb instructions (`tBcc`, `tLDRpci`, `tADR`, `tB`) or turn `tCBZ/tCBNZ` into `tHINT` when ranges or interworking constraints demand it.
- Dependencies/integration: heavily coupled to `ARMFixupKinds.h`, `ARMAddressingModes.h`, `ARMMCTargetDesc.h`, `MCAssembler`/`MCContext`/`MCSubtargetInfo`, ELF/Mach-O symbol typing, and backend subclasses (`Darwin`, `ELF`, `WinCOFF`); `needsInterworking` and `shouldForceRelocation` connect assembler-time encoding to linker-visible ARM/Thumb state.
- ABI/object-format behavior: Mach-O may inject the Thumb bit into MOVW/MOVT and `.word` addends for external Thumb functions; COFF rejects unresolved Thumb branch relocations with nonzero symbol offsets for certain relocation kinds; ELF keeps some MOVW/MOVT high-half adjustments unresolved so the linker can finish them.
- Risks/study notes: this file embeds many off-by-4/off-by-8 and halfword-swapping rules, so endianness and Thumb-vs-ARM PC semantics are easy regression points; `getFixupKindInfo` ordering must stay identical to `ARMFixupKinds.h`; `evaluateFixup`’s pre-seeding for Thumb alignment is subtle and specifically guards relaxation/stretch epoch mismatches.
