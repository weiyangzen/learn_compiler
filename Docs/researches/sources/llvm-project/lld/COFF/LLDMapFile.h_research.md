# Research: sources/llvm-project/lld/COFF/LLDMapFile.h

## Purpose
`LLDMapFile.h` declares the public entry point for emitting LLD's COFF-specific hierarchical map file.

## Important APIs and Data Structures
It forward-declares `COFFLinkerContext` and declares `void writeLLDMapFile(const COFFLinkerContext &ctx);`. No map data structures are exposed.

## Control Flow
Callers include this header and invoke `writeLLDMapFile` after output sections and symbol RVAs are available. The implementation handles the no-output-file case internally.

## Dependencies
The header intentionally has minimal dependencies: only the namespace, context forward declaration, and function declaration.

## Integration Points
This header is the boundary between the COFF writer/driver pipeline and `/lldmap` emission. It avoids coupling callers to symbol grouping or formatting internals.

## Risks
The const context parameter means map generation should be read-only. Any future need to cache formatting state in the context would require reconsidering that contract.

## Test and Build Signals
Build failures would be signature or namespace mismatches. Runtime behavior is covered by `/lldmap` tests against `LLDMapFile.cpp`.

