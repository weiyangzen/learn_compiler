# Research: sources/llvm-project/lld/wasm/MapFile.h

## Purpose
`MapFile.h` provides the small public interface for emitting wasm linker map files. It declares the output-section type and the `writeMapFile()` entry point.

## Important APIs/Data Structures
The only API is `void writeMapFile(llvm::ArrayRef<OutputSection *> outputSections)`. `OutputSection` is forward-declared to keep dependencies minimal, and LLVM `ArrayRef` supplies the view over writer-owned output sections.

## Control Flow
Writer code passes the finalized output section list to `writeMapFile()`. The implementation decides whether map output is enabled, opens the configured destination, and emits section/chunk/symbol rows.

## Dependencies
The header depends only on `llvm/ADT/ArrayRef.h` and the `lld::wasm` namespace. The implementation pulls in concrete output, input, symbol, and synthetic-section headers.

## Integration Points
This header is the integration boundary between writer layout code and map-file reporting. It avoids exposing map internals such as symbol grouping or formatting helpers.

## Risks
The API assumes output sections have stable offsets, sizes, and child chunk placement before the call. Passing partially finalized sections would not be detected at the header boundary.

## Test/Build Signals
Build signals are straightforward include/link checks. Runtime tests should enable map output and compare section, segment, input chunk, and symbol rows after normal writer finalization.
