# Research: sources/llvm-project/lld/COFF/MapFile.h

## Purpose
`MapFile.h` declares the entry point for emitting the link.exe-compatible COFF `/map` file.

## Important APIs and Data Structures
It forward-declares `COFFLinkerContext` and declares `void writeMapFile(COFFLinkerContext &ctx);`. Internal formatting and symbol collection structures are hidden in `MapFile.cpp`.

## Control Flow
Callers invoke `writeMapFile` after final output layout and symbol RVAs are known. The implementation decides whether an output path is configured.

## Dependencies
The header has only a forward declaration and function declaration, keeping map internals isolated.

## Integration Points
This is the public boundary for the COFF writer/driver to request `/map` output without depending on formatting details.

## Risks
The non-const context reflects timer updates and possibly other accounting. Call sites must ensure layout is complete before calling.

## Test and Build Signals
Build failures would normally be signature mismatches. Behavioral coverage belongs to `/map` tests for `MapFile.cpp`.

