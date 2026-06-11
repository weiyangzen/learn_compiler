# Research: sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMMCAsmInfo.cpp

Source group: `group-006488-1644c502fdcb`
Grouped report: `Docs/researches/groups/group-006488-1644c502fdcb_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMMCAsmInfo.cpp`
- Purpose: defines target-specific `MCAsmInfo` variants for Darwin, ELF, Microsoft COFF, and GNU COFF, plus ARM specifier-expression printing/constructors.
- Important symbols: `atSpecifiers[]` maps ARM/COFF target specifiers to textual suffixes; each `*MCAsmInfo` constructor sets comment syntax, alignment semantics, exception model, debug support, endianness, and max instruction length; `ARM::printSpecifierExpr` prints `:upper16:`, `:lower16:`, and Thumb byte-slice forms.
- Dependencies: `ARMMCAsmInfo.h`, `MCExpr`, `Triple`, and `raw_ostream`.
- Integration role: establishes assembler syntax/ABI defaults per object format, including whether specifiers print as `foo(plt)` or `foo@PLT`, whether external assemblers need DWARF register numbers, and what exception-handling flavor to advertise.
- Notable configuration: ELF/Darwin/COFF all use `@` as comment prefix here; `MaxInstLength = 6` accounts for implicit-IT conditional Thumb instructions; ELF defaults to ARM EHABI except on NetBSD, while Darwin chooses SjLj except watch ABI.
- Risks/study notes: `setUseIntegratedAssembler(false)` for ELF changes CFI register rendering due to external `gas` limitations; specifier printing deliberately refuses relocatable evaluation in the corresponding headers, so these expressions are intended to survive to relocation handling.
