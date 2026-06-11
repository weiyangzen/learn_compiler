# Research: sources/llvm-project/llvm/include/llvm/MC/MCDirectives.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCDirectives.h`
Purpose: shared enums for target-specific assembler directives and attributes. Important symbols: `MCSymbolAttr`, `MCDataRegionType`, `MCVersionMinType`. Dependencies: none. Integration role: normalizes directive semantics across parsers/streamers/object writers, especially for symbol attributes such as ELF type, Mach-O weak/private extern, GOFF linkage, and COFF weak anti-dependency. Risks/study notes: enum is cross-format and large; consumers must interpret only attributes meaningful for their object format.
