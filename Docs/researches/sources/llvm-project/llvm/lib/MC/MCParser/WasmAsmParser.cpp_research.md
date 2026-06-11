# Research: sources/llvm-project/llvm/lib/MC/MCParser/WasmAsmParser.cpp

Source group: `group-006361-ac14457673cb`
Grouped report: `Docs/researches/groups/group-006361-ac14457673cb_research.md`

## `sources/llvm-project/llvm/lib/MC/MCParser/WasmAsmParser.cpp`
- Purpose: WebAssembly object-format parser extension for generic assembler directives; this is explicitly for wasm object sections/symbol attributes, not instruction parsing.
- Important symbols:
  - `WasmAsmParser`: `MCAsmParserExtension` registering handlers for `.text`, `.data`, `.section`, `.size`, `.type`, `.ident`, and visibility/binding directives.
  - `parseSectionDirective`, `parseSectionFlags`, `parseGroup`: parse wasm-specific section syntax, flags, passive segments, and comdat grouping.
  - `parseDirectiveType`: maps `.type foo,@function|@global|@object` onto `MCSymbolWasm` type tags.
- Dependencies/integration:
  - Uses `MCSectionWasm`, `MCSymbolWasm`, `MCObjectFileInfo`, and `BinaryFormat/Wasm` flag constants.
  - Installs handlers through `MCAsmParser::addDirectiveHandler`, so generic parser dispatch reaches this extension from the main assembler parser.
  - Section creation goes through `MCContext::getWasmSection(...)`, then `MCStreamer::switchSection(...)`.
- Notable behavior/configuration:
  - `.data` actively switches to the target’s data section; `.text` is currently a no-op.
  - `.section` infers `SectionKind` from the section name prefix and parses flags string characters: `p` passive, `G` group, `T` TLS, `S` strings, `R` retain.
  - Passive mode is validated to data sections only.
  - `.size` ignores function symbol sizes and emits ELF-style size info only for non-functions.
- Risks/study notes:
  - `.text` being a FIXME no-op means behavior relies on surrounding assembler defaults.
  - `parseSectionFlags` uses `-1U` as an invalid sentinel in a `uint32_t`; callers handle it, but the API is intentionally non-type-safe.
  - `.type` assumes the current section is a `MCSectionWasm` when checking comdat grouping for functions.
  - Good entry point: `Initialize()` shows exactly which directives wasm overrides from the generic parser.
