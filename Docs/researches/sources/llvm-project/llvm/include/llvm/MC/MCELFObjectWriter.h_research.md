# Research: sources/llvm-project/llvm/include/llvm/MC/MCELFObjectWriter.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCELFObjectWriter.h`
Purpose: ELF object-writer API and concrete writer state. Important symbols: `ELFRelocationEntry`, abstract `MCELFObjectTargetWriter` with `getRelocType`, `needsRelocateWithSymbol`, N64 relocation packing helpers, and `ELFObjectWriter` with relocation maps, renames, weakrefs, symvers, ABI flags, and `writeObject()`. Dependencies: ELF binary format, `MCObjectWriter`, `MCSectionELF`, symbols/fixups/values, target options. Integration role: final ELF serialization layer that translates generic fixups and symbols into ELF sections/relocations/headers. Risks/study notes: ELF policy is dense here: REL vs RELA, section-symbol use, ABI version overrides, GNU ABI tracking, `.symver`, and rename/weakref handling can all affect object compatibility.
