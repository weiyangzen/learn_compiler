# Research: sources/llvm-project/llvm/lib/MC/MCParser/COFFAsmParser.cpp

Source group: `group-006359-aa2ad153e662`
Grouped report: `Docs/researches/groups/group-006359-aa2ad153e662_research.md`

## `sources/llvm-project/llvm/lib/MC/MCParser/COFFAsmParser.cpp`

COFF-specific `MCAsmParserExtension`. It plugs into the generic parser to own COFF section syntax, symbol-definition directives, relocation helpers, COMDAT/linkonce behavior, and Win64 SEH directives.

Important symbols and configuration:
- `COFFAsmParser::Initialize()` registers handlers for `.text/.data/.bss`, `.section/.pushsection/.popsection`, symbol-def directives (`.def/.scl/.type/.endef`), COFF relocation/index helpers (`.secrel32`, `.symidx`, `.secidx`, `.secnum`, `.secoffset`, `.rva`), weak directives, `.linkonce`, `.safeseh`, and SEH directives.
- `parseSectionFlags()` converts GNU-style flag strings to COFF `IMAGE_SCN_*` bits, including special handling for BSS/data/code/shared/discardable/read/write/not-readable/info.
- `parseSectionArguments()` parses COFF `.section` syntax, optional COMDAT type/symbol, and optional unique section IDs, then materializes sections through `MCContext::getCOFFSection`.
- SEH directives emit Windows unwind metadata via `MCStreamer` (`emitWinCFIStartProc`, `emitWinEHHandler`, `emitWinCFIAllocStack`, etc.).

Dependencies and integration:
- Depends on `MCAsmParserExtension` dispatch from `AsmParser`, `MCSectionCOFF`, COFF constants from `llvm/BinaryFormat/COFF.h`, `Triple` for ARM/Thumb 16-bit code section flagging, and streamer methods that serialize COFF-specific metadata.
- Uses generic parser helpers (`parseSymbol`, `parseAbsoluteExpression`, `parseMany`, `TokError`, `Error`) rather than duplicating low-level token logic.

Risks and edge cases:
- Section flag parsing is permissive in some areas and COFF-specific; incorrect flag combinations are diagnosed only for a few obvious conflicts.
- `.section` COMDAT parsing assumes particular token ordering and defaults to `IMAGE_COMDAT_SELECT_ANY` before explicit parsing; malformed mixed syntax is easy to trip.
- `.linkonce` mutates the current section in place and rejects associative COMDAT, so caller state matters.
- `.secrel32` and `.rva` have explicit offset range checks; out-of-range diagnostics are precise, but only absolute-expression forms shown here are supported.

Study notes:
- Read `Initialize()` first to see the COFF surface area.
- Then follow `parseSectionArguments()` and `parseSectionFlags()`; they explain most COFF section semantics.
- SEH handlers are thin wrappers over streamer emission, so unwind semantics mostly live elsewhere.
