# Research: sources/llvm-project/llvm/lib/MC/MCParser/ELFAsmParser.cpp

Source group: `group-006360-92f8738edeee`
Grouped report: `Docs/researches/groups/group-006360-92f8738edeee_research.md`

## `sources/llvm-project/llvm/lib/MC/MCParser/ELFAsmParser.cpp`
- Purpose: ELF-specific parser extension implementing common ELF assembler directives for sections, symbol visibility/type/versioning, subsection selection, and ELF note/profile metadata.
- Important symbols/configuration: `ELFAsmParser`, `parseSectionSwitch`, `parseSectionArguments`, `parseSectionName`, `parseSectionFlags`, `parseSunStyleSectionFlags`, `maybeParseSectionType`, `parseGroup`, `parseLinkedToSym`, and directive handlers for `.section`, `.pushsection`, `.popsection`, `.size`, `.type`, `.symver`, `.version`, `.weakref`, `.subsection`, and visibility directives.
- Dependencies: uses `MCAsmParser`, `MCAsmParserExtension`, `AsmLexer`, `MCContext`, `MCStreamer`, `MCSymbolELF`, `MCSectionELF`, `MCAsmInfo`, ELF constants from `llvm/BinaryFormat/ELF.h`, and `Triple` for arch/OS-specific flag/type rules.
- Integration role: parses ELF section declarations into `getELFSection(...)` calls with resolved type/flags/entry-size/group/linked-symbol/unique-id metadata; also emits symbol attributes and ELF-specific records like `.symver`, `.version` note contents, and `.size`.
- Risks/edge cases: section grammar is complex and stateful; compatibility behavior intentionally permits some repeated-section mismatches and target exceptions (`.eh_frame` on x86-64, MIPS `.debug_*`); flag parsing depends on target architecture; `.symver` temporarily changes lexer `@` behavior; `.pushsection` can parse a subsection expression before flags; diagnostics rely on subtle ordering in `parseSectionArguments`.
- Study notes: this is the main reference for LLVM’s ELF `.section` grammar, including GNU/Solaris variants, group/comdat handling, SHF/section-type inference, and consistency checks after `switchSection`; also shows reuse of base helper `maybeParseUniqueID` from `MCAsmParserExtension`.
