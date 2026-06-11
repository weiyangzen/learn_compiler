# Research: sources/llvm-project/llvm/lib/MC/MCParser/DarwinAsmParser.cpp

Source group: `group-006360-92f8738edeee`
Grouped report: `Docs/researches/groups/group-006360-92f8738edeee_research.md`

## `sources/llvm-project/llvm/lib/MC/MCParser/DarwinAsmParser.cpp`
- Purpose: Mach-O/Darwin-specific `MCAsmParserExtension` that registers and implements Darwin assembler directives, especially section-switching, symbol metadata, zero-fill/TLS directives, data-region markers, and OS/build version directives.
- Important symbols/configuration: `DarwinAsmParser`, `addDirectiveHandler`, `parseSectionSwitch`, `LastVersionDirective`, many `parseSectionDirective*` helpers mapping legacy Darwin directives to fixed Mach-O segment/section/type/align/stub-size tuples, plus `parseVersionMin`/`parseBuildVersion` for deployment target metadata.
- Dependencies: tightly coupled to `MCAsmParser`, `AsmLexer`, `MCStreamer`, `MCContext`, `MCSectionMachO`, `MCSymbol`, Mach-O constants from `llvm/BinaryFormat/MachO.h`, and `Triple` for target OS checks.
- Integration role: converts textual Darwin directives into streamer actions such as `switchSection`, `emitSymbolAttribute`, `emitZerofill`, `emitTBSSSymbol`, `emitVersionMin`, `emitBuildVersion`, `emitLinkerOptions`, and `emitDataRegion`; this is the parser-side bridge from assembly syntax to Mach-O object semantics.
- Risks/edge cases: many directives are syntax-sensitive and reject trailing tokens; some behavior is explicitly approximate or incomplete (`.dump`, `.load`, `.lsym`, section alignment FIXME comments, arch-specific FIXME comments, hacky `Segment == "__TEXT"` text detection); `.secure_log_unique` depends on `AS_SECURE_LOG_FILE` and mutates external state; version directives warn on target/OS mismatch and silently allow later override.
- Study notes: good file to trace how legacy assembler spellings are normalized into `MCStreamer` APIs; useful hotspots are `.section` parsing via `MCSectionMachO::ParseSectionSpecifier`, deprecation warnings for coal sections, and the separation between syntactic validation here versus final object emission in streamer/context layers.
