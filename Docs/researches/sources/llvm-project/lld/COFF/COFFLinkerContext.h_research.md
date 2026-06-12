# Research: sources/llvm-project/lld/COFF/COFFLinkerContext.h

## Purpose

`COFFLinkerContext.h` defines the central mutable state container for a COFF link in LLD. It gathers driver state, symbol tables, input ownership lists, output sections, PDB/type information, timers, configuration, and ARM64X dynamic relocation state.

## Important APIs and Data Structures

The main type is `COFFLinkerContext`, derived from `CommonLinkerContext`. It owns `LinkerDriver driver`, `SymbolTable symtab`, optional `hybridSymtab`, `COFFOptTable`, input-file instance vectors/maps, `mergeChunkInstances`, type-server/precompiled-type maps, `outputSections`, fake LTO sections/chunks, many `Timer` objects, optional `PDBStats`, `Configuration config`, and `DynamicRelocsChunk *dynamicRelocs`.

## Control Flow

Inline helpers choose or iterate symbol tables. `getSymtab(machine)` returns the native ARM64 table for ARM64 when a hybrid table exists, otherwise the main table. `forEachSymtab` visits native then main. `forEachActiveSymtab` skips the native table on pure ARM64EC but includes it for ARM64X. `getOutputSection` maps a chunk's `osidx` to the output-section vector.

## Dependencies

The header includes COFF backend headers for chunks, configuration, debug types, driver, input files, PDB, symbol table, writer, plus common linker context and LLVM timers.

## Integration Points

Almost every COFF backend subsystem accepts or reaches this context: driver parsing, symbol resolution, chunk allocation, ICF/GC, map generation, writer output, PDB type merging, LTO, ARM64EC/ARM64X handling, and dynamic relocations.

## Risks

Because it is broad shared state, ownership and lifetime mistakes can affect the whole link. Hybrid ARM64EC/ARM64X symbol-table selection is subtle. `getOutputSection` depends on finalized `osidx` values using one-based indexing.

## Test and Build Signals

Signals include successful COFF links across ordinary, LTO, PDB, MinGW, and ARM64EC/ARM64X scenarios. Unit and lit tests that exercise hybrid symbol tables, output-section layout, and timer reporting indirectly validate the context.
