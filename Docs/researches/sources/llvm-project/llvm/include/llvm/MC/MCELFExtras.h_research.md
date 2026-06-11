# Research: sources/llvm-project/llvm/include/llvm/MC/MCELFExtras.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCELFExtras.h`
Purpose: utility for compact ELF relocation encoding as CREL. Important symbol: template `ELF::encodeCrel`. Dependencies: ELF constants, endian-agnostic integer helpers, LEB128 emission, raw stream. Integration role: shared low-level encoder for relocation-table compression, parameterized by relocation container type and conversion function. Risks/study notes: encoding depends on offset monotonicity/delta properties and shared-header bit packing; callers must provide `ToCrel` producing compatible `r_offset/r_symidx/r_type/r_addend` fields.
