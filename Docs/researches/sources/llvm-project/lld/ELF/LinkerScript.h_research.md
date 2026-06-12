# Research: sources/llvm-project/lld/ELF/LinkerScript.h

## Purpose
`LinkerScript.h` declares lld ELF's in-memory representation and evaluator interface for linker scripts. It models expressions, symbol assignments, output section commands, input section patterns, memory regions, PHDRS commands, INSERT/NOCROSSREFS directives, section classes, and the stateful `LinkerScript` engine that places sections and assigns addresses.

## Important APIs/Data Structures
- `ExprValue` represents evaluated expression values with optional section relativity, absolute forcing, alignment, symbol type, and source location.
- `Expr` is a deferred expression callback used by parsed script syntax.
- `SectionCommand` is the common base for `SymbolAssignment`, output section descriptions, `InputSectionDescription`, `ByteCommand`, and section class commands.
- `SymbolAssignment` stores assignment/provide/hidden state, command string for map output, assigned address, and size.
- `MemoryRegion` stores parsed MEMORY origin/length expressions, flag filters, and current allocation position.
- `SectionPattern` and `InputSectionDescription` implement file/section pattern matching, EXCLUDED_FILE, sorting policies, flags filters, class references, matched section lists, and temporary thunk sections.
- `ByteCommand`, `InsertCommand`, `NoCrossRefCommand`, and `PhdrsCommand` model data emission, output-section reordering, cross-reference restrictions, and program headers.
- `LinkerScript` owns `sectionCommands`, memory regions, PHDRS commands, kept sections, referenced symbols, orphan tracking, provide maps, non-contiguous spill lists, section classes, and the stateful address-assignment machinery.

## Control Flow
The parser populates `LinkerScript` command vectors and expression callbacks. Early phases call `declareSymbols` and `addScriptReferencedSymbolsToSymTable` so symbol table and LTO see script references. Section processing matches input sections to output descriptions, discards `/DISCARD/`, handles classes and potential spills, and adds orphan sections. Later phases assign memory regions, create program headers, repeatedly assign addresses and symbol values until stable, spill sections when regions overflow, allocate file/program headers, and finally check recorded script conditions.

## Dependencies
This header depends on `Config.h`, `InputSection.h`, `Writer.h`, lld string helpers, LLVM arrays/maps/vectors/string refs, and standard function/memory utilities. It forwards output descriptors, sections, symbols, files, thunk sections, and section-class types.

## Integration Points
Input section matching uses `InputFile::getNameForScript`, section flags, and `InputSectionBase` parents. `MarkLive` queries `shouldKeep` and `referencedSymbols` for GC roots. `MapFile` traverses `sectionCommands`, `SymbolAssignment`, `ByteCommand`, and output sections for report generation. Writer and program-header creation consume assigned output section addresses, memory regions, PHDR mappings, and header allocation results. LTO depends on script-defined symbol placeholders to avoid unsafe inlining.

## Risks
Expression callbacks depend on transient `AddressState`, so evaluating them outside valid phases can produce missing-location-counter errors. Symbol assignment convergence depends on repeated address assignment and can be invalidated by late layout changes. Non-contiguous spill logic introduces placeholder sections and must clean them up. PROVIDE behavior must remain stable before and after GC. Pattern caches store most recent file matches and require object identity to remain stable.

## Test/Build Signals
Signals include linker-script expression tests, PROVIDE/HIDDEN tests, MEMORY/PHDRS placement tests, `/DISCARD/`, KEEP with `--gc-sections`, INSERT/OVERWRITE_SECTIONS tests, orphan handling diagnostics, section class/non-contiguous region spill tests, map-file output tests, LTO script-symbol tests, and cross-target address/layout tests.
