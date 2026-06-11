# Research: sources/llvm-project/llvm/include/llvm/Object/XCOFFObjectFile.h

Source group: `group-006225-a593dc9a1d0b`
Grouped report: `Docs/researches/groups/group-006225-a593dc9a1d0b_research.md`

## `sources/llvm-project/llvm/include/llvm/Object/XCOFFObjectFile.h`
- Purpose: declares LLVM’s XCOFF `ObjectFile` backend and a large set of XCOFF ABI structs, symbol/auxiliary entry wrappers, relocation helpers, loader-section readers, and traceback-table parsing.
- Important symbols: `XCOFFObjectFile`; file/aux/section header structs for 32/64-bit; loader-section structs; `XCOFFCsectAuxRef`; `XCOFFSymbolRef`; `xcoff_symbol_iterator`; `TBVectorExt`; `XCOFFTracebackTable`.
- Dependencies/integration: depends on `BinaryFormat/XCOFF.h`, endian wrappers, `ObjectFile`; exposes both generic object semantics and many XCOFF-only details such as csects, loader symbols, exception tables, string-table indirection, and traceback metadata.
- Risks/study notes: this is one of the densest ABI surfaces in the set. Many structs differ between 32- and 64-bit XCOFF with subtly different field layouts, and numerous APIs expose raw pointer arithmetic into mapped storage. Start by understanding symbol/aux-entry layout and section-number semantics.
