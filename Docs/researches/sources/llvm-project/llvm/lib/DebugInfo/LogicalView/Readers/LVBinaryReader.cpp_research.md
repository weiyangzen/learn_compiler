# Research: sources/llvm-project/llvm/lib/DebugInfo/LogicalView/Readers/LVBinaryReader.cpp

Source group: `group-006326-929edc26262f`
Grouped report: `Docs/researches/groups/group-006326-929edc26262f_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/LogicalView/Readers/LVBinaryReader.cpp`
- Purpose: shared binary-reader utilities for symbol-table correlation, section/address mapping, target/disassembler setup, instruction decoding, and merging disassembled instructions with source line records.
- Important symbols/configuration:
  - `LVSymbolTable` stores symbol name -> `{Scope, Address, SectionIndex, IsComdat}` and supports late reconciliation between object symbols and logical scopes.
  - `mapVirtualAddress(const ObjectFile&)` / overload for `COFFObjectFile` collect executable text sections, identify `.text`/`CODE`/`.code`, record section ranges, and trigger symbol-range mapping.
  - `loadGenericTargetInfo()` initializes LLVM MC machinery (`MCRegisterInfo`, `MCAsmInfo`, `MCSubtargetInfo`, `MCInstrInfo`, `MCDisassembler`, `MCInstPrinter`) needed for disassembly.
  - `createInstructions(...)` decodes machine code bytes into `LVLineAssembler` entries if `options().getPrintInstructions()` is enabled.
  - `processLines(...)` merges debug-line records and instruction lines by address, then assigns them to lexical scopes via section range maps.
  - COMDAT-specific logic in `processLines(LVLines*, LVSectionIndex)` buckets zero-address groups and matches them against section sizes.
  - `includeInlineeLines(...)` merges previously collected inlinee line sets into a compile unit’s line stream and annotates call lines.
- Dependencies:
  - LLVM object/disassembly stack (`object::SectionRef`, `MCDisassembler`, `MCInstPrinter`, target registry).
  - Compile-unit/public-name/range abstractions exposed by LogicalView (`CompileUnit`, `LVRange`, `LVLine`, `LVScope`).
  - Reader options such as `getPrintInstructions()`, `getPrintLines()`, `getWarningLines()`.
- Integration role: concrete readers use this base layer once they have symbol/line/range metadata. It is what turns raw address-bearing debug data into a mixed source+instruction logical line tree attached to scopes.
- Risks:
  - `createInstructions()` compensates for size mismatches by using `Size + 1`; that is pragmatic but signals imperfect upstream size data.
  - Section lookup differs between COFF and non-COFF (`SectionIndex` semantics differ), so bugs here can misplace disassembly.
  - COMDAT bucket matching by section size is heuristic; equal-sized groups/sections are explicitly called “unlikely” but possible.
  - `processLines()` mutates and moves stored instruction vectors; ordering/lifetime is subtle.
- Study notes:
  - The most important flow is: symbol table -> section mapping -> disassembly -> line merge -> scope assignment.
  - `LVBinaryReader` does not parse debug formats directly; it supplies the address/range/instruction substrate both DWARF and CodeView readers can reuse.
