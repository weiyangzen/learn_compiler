# Research: sources/llvm-project/lld/MachO/InputFiles.cpp

## Purpose
`InputFiles.cpp` is the Mach-O input ingestion implementation for lld. It parses native object files, archives, bitcode files, dylibs, and TBD interface files into `InputFile`, `Section`, `InputSection`, and `Symbol` objects used by the rest of the Mach-O linker. It also handles fat binary slice selection, platform and architecture compatibility checks, subsection splitting, relocation decoding, unwind metadata registration, archive extraction, dylib reexports, and ThinLTO path naming.

## Important APIs/Data Structures
The file implements `toString(const InputFile *)`, `toString(const Section &)`, `readFile`, `extract`, `ObjFile::parse`, `ObjFile::parseLazy`, `ObjFile::parseSections`, `ObjFile::parseSymbols`, `ObjFile::parseRelocations`, `ObjFile::registerCompactUnwind`, `ObjFile::registerEhFrames`, `DylibFile` constructors and symbol parsing, `ArchiveFile::addLazySymbols`/`fetch`, and `BitcodeFile::parse`/`parseLazy`. Global state includes `macho::inputFiles`, `macho::cachedReads`, `macho::tar`, and `macho::unprocessedLCLinkerOptions`. Core transient structures include `CallGraphEntry`, `FDE`, CIE parsing state, archive child tracking sets, and dylib hidden-symbol state.

## Control Flow
The main object path starts in `ObjFile` construction, dispatches to either lazy symbol parsing or full parsing based on `lazy`, then validates architecture/platform, collects `LC_LINKER_OPTION`, parses segment sections, parses symbols, decodes relocations, loads debug compile unit information, and registers compact unwind and EH frame associations. Section parsing creates cstring, word literal, record-sized, EH frame, or concatenated input sections and records `objCImageInfo` and address-significance sections. Symbol parsing first groups section symbols, then splits sections by symbols when `MH_SUBSECTIONS_VIA_SYMBOLS` is enabled, and deliberately processes undefined symbols after definitions so lazy archive fetch order is stable.

Relocation parsing validates target-specific relocation attributes, handles paired addend/subtractor records, resolves local section references to subsections, and attaches relocations to their containing subsection. Dylib loading reads export tries or TBD symbol lists, processes `$ld$` control symbols before normal exports, follows reexports via install-name search, and handles flat namespace dependent dylibs. Archive loading either registers lazy archive symbols from the index or creates lazy child files when no symbol table exists. Bitcode parsing wraps LLVM LTO symbols in lld symbols and preserves lazy extraction behavior.

## Dependencies
This implementation depends on Mach-O format definitions, LLVM object/archive APIs, LLVM TextAPI/TAPI interfaces, LTO input files, DWARF helpers, `Config`, `Driver`, `Dwarf`, `EhFrame`, `ExportTrie`, `InputSection`, `ObjC`, `SymbolTable`, `Symbols`, `SyntheticSections`, and `Target`. It also uses lld allocator/saver ownership conventions, the global symbol table, target relocation attributes, and command-line configuration such as platform, architecture, dead-strip, LTO, search paths, and reproduction tar output.

## Integration Points
Parsed `InputFile` instances are inserted into `inputFiles` and feed symbol resolution, layout, live marking, LTO, map-file emission, Objective-C handling, and writer finalization. `readFile` is used by driver/dylib search paths and caches memory buffers. `ObjFile` sections become `InputSection` objects consumed by output-section assignment and relocation writing. `DylibFile` symbols become `DylibSymbol`s in the symbol table, and archive lazy symbols trigger later `extract`. Unwind registration connects `Defined` symbols to original unwind entries used by unwind synthesis and dead stripping.

## Risks
The highest risks are format edge cases: fat archive bounds, malformed symbol section indices, unsorted relocations, paired relocation assumptions, unsupported scattered relocations, and incomplete DWARF/EH encoding generality. Dylib reexport search and `$ld$` symbol handling are sensitive to deployment target, rpaths, platform compatibility, and hidden-symbol ordering. Subsection splitting affects relocation addends, ICF, dead stripping, and unwind association. Lazy archive and bitcode extraction changes symbol resolution timing, so apparently small changes can cause duplicate symbol or missing-symbol regressions.

## Test/Build Signals
Relevant signals are Mach-O object parsing tests, archive lazy-load tests, fat binary architecture mismatch tests, dylib/TBD/reexport tests, ThinLTO tests, dead-strip and unwind tests, and relocation diagnostics. A full lld MachO test run should catch most regressions. No build or tests were run for this research report.
