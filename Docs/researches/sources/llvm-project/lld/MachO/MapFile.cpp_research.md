# Research: sources/llvm-project/lld/MachO/MapFile.cpp

## Purpose
`MapFile.cpp` implements Mach-O lld's `-map` output. It writes a text file mapping output address ranges to sections, symbols, cstring literals, stubs, pointers, unwind info, and dead-stripped contents. The output is intended to resemble ld64-style map files while using lld's internal section and symbol model.

## Important APIs/Data Structures
The public entry point is `macho::writeMapFile()`. Internal structures are `CStringInfo` and `MapInfo`. `gatherMapInfo` collects referenced files, dead symbols, live cstrings per output section, and dead cstrings. Helper functions include `printFileName`, `printStubsEntries`, `printNonLazyPointerSection`, and `getSymSizeForMap`.

## Control Flow
`writeMapFile` returns immediately if `config->mapFile` is empty. Otherwise it opens the map file, prints output path and architecture, calls `gatherMapInfo`, assigns file ordinals, prints non-hidden output sections, then prints symbols by walking output segments and section kinds. Concat output sections print their `Defined` symbols in output order; text output sections interleave thunks; cstring output sections print gathered literal values sorted by address; synthetic stubs, lazy pointers, GOT/TLV pointers, unwind info, stub helper, and Objective-C method lists have custom entries. If dead stripping is enabled, it prints dead symbols and dead cstrings.

## Dependencies
This file depends on config, input files, input sections, concat/text output sections, output segments, symbols, synthetic sections, target word/stub sizes, LLVM dense maps, parallel sorting, path utilities, and time tracing. It depends on liveness and final output addresses already being established.

## Integration Points
The map writer is an observer of final linker state. It consumes `inputFiles`, `outputSegments`, synthetic section singletons in `in`, and symbol/file associations. `CStringInputSection` integration is special because merged cstring output sections do not retain direct file provenance, so `gatherMapInfo` reconstructs that mapping from input pieces before printing.

## Risks
Map output is sensitive to final ordering, liveness, and file ordinal assignment. It includes dead-stripped symbols, so it must distinguish non-prevailing/coalesced definitions and avoid cstring symbols in favor of literal values. ICF body-folded symbols report size zero. CString duplicates at the same address print zero size after the first occurrence. Missing synthetic section cases produce incomplete maps rather than link failures.

## Test/Build Signals
Tests should compare map output for ordinary object files, archives, dylibs, cstrings, dead stripping, ICF, stubs/lazy pointers/GOT/TLV entries, thunks, Objective-C method lists, and hidden output sections. No build or tests were run for this research report.
