# Research: sources/llvm-project/lld/COFF/MinGW.h

## Purpose
`MinGW.h` declares MinGW-specific linker helpers for automatic exports, `.def` file output, and GNU `-wrap` support.

## Important APIs and Data Structures
`AutoExporter` exposes `addWholeArchive`, `addExcludedSymbol`, and `shouldExport`, with exclusion sets for symbols, prefixes, suffixes, libraries, and objects. The header also declares `writeDefFile`, `addWrappedSymbols`, and `wrapSymbols`.

## Control Flow
Users construct `AutoExporter` with a symbol table and manual excludes, optionally adjust exclusions, then call `shouldExport` for candidate symbols. Wrapping is split into setup from parsed arguments and later pointer rewriting.

## Dependencies
The header depends on `Config`, `Symbols`, LLD common aliases, LLVM arrays/dense sets/string sets, option argument lists, and vectors. It forward-declares `COFFLinkerContext`.

## Integration Points
The declarations are used by the COFF driver/export path and symbol-resolution pipeline when MinGW-compatible behavior is enabled.

## Risks
The public exclusion sets are mutable, which is flexible but lets callers alter export policy directly. `manualExcludeSymbols` is a referenced set and must outlive the exporter.

## Test and Build Signals
Build failures would come from symbol/export type changes or option-list API changes. Behavioral tests are in the MinGW export and wrap paths implemented by `MinGW.cpp`.

