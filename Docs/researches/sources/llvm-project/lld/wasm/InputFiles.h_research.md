# Research: sources/llvm-project/lld/wasm/InputFiles.h

## Purpose
`InputFiles.h` declares the file abstraction layer for wasm lld. It distinguishes regular wasm objects, wasm shared objects, LLVM bitcode, and stub libraries, and exposes the parse and relocation-translation operations used by the driver, symbol table, LTO, and relocation writer.

## Important APIs/Data Structures
`InputFile` carries kind, memory buffer, archive name, symbol vector, liveness, and lazy archive/start-lib state. `WasmFileBase` owns a `WasmObjectFile`. `ObjFile` exposes parse routines, relocation translation helpers, wasm section pointers, type maps, table-entry maps, kept COMDATs, chunk/element vectors, and symbol accessors. `SharedFile`, `BitcodeFile`, and `StubFile` provide specialized parse behavior. Top-level helpers are `createObjectFile`, `readFile`, and `replaceThinLTOSuffix`; `tar` is the reproduce archive writer.

## Control Flow
The driver creates file objects from buffers and archives. `SymbolTable::addFile()` decides whether to parse eagerly, scan lazily, process shared/stub metadata, or add bitcode to the LTO set. After parsing, other phases treat `ObjFile` as the owner of chunks, elements, symbols, and input-to-output type/index mappings.

## Dependencies
The header depends on `Symbols.h`, LLVM dense containers, LLVM LTO, wasm object support, memory buffers, target triples, and optional/vector support. It forward-declares chunk and element classes to avoid pulling in all chunk definitions.

## Integration Points
`InputChunks` stores `ObjFile *` owners and asks them to calculate relocated values. `Relocations.cpp` uses type maps and symbol accessors. `MarkLive.cpp` visits object init functions, segments, globals, tags, and tables. `LTO.cpp` consumes `BitcodeFile` objects and produces new `ObjFile`s. `Driver.cpp` and `SymbolTable.cpp` own high-level file lifecycle.

## Risks
The header exposes mutable vectors used across phases, so phase ordering is essential: parse before relocation scan, LTO before final object layout, and no new bitcode after `BitcodeFile::doneLTO`. `InputFile::live` is initialized from GC config, making construction before option finalization risky. Lazy file state controls archive extraction and must not be toggled accidentally.

## Test/Build Signals
Compilation exercises cross-header relationships. Behavioral tests should cover each `Kind`, lazy archive/start-lib handling, object/shared/bitcode/stub parsing, wasm32/wasm64 checks, reproduce tar input capture, and relocation translation through `ObjFile` methods.
