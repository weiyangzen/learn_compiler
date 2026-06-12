# Research: sources/llvm-project/lld/wasm/InputFiles.cpp

## Purpose
`InputFiles.cpp` implements loading and parsing for wasm object files, shared objects, LLVM bitcode files, and stub libraries. It translates raw input buffers into symbols, chunks, elements, relocation arrays, COMDAT decisions, and LTO-visible symbol records.

## Important APIs/Data Structures
Key APIs are `readFile`, `createObjectFile`, `InputFile::checkArch`, `ObjFile::parse`, `ObjFile::parseLazy`, `ObjFile::calcNewIndex`, `ObjFile::calcNewValue`, `ObjFile::calcNewAddend`, `SharedFile::parse`, `StubFile::parse`, `BitcodeFile::parse`, and `BitcodeFile::parseLazy`. Major data structures are `ObjFile` vectors of `InputChunk`, `InputFunction`, `InputGlobal`, `InputTag`, and `InputTable`; `BitcodeFile::obj`; `StubFile::symbolDependencies`; and per-object `typeMap`, `typeIsUsed`, table entries, and kept COMDAT flags.

## Control Flow
`readFile()` owns input buffers and optionally appends them to a reproduce tar. `createObjectFile()` dispatches by magic to `ObjFile`, `SharedFile`, or `BitcodeFile`. `ObjFile::parse()` validates relocatable wasm, builds table-entry maps, records COMDAT retention, creates custom chunks, segments, functions, tables, globals, tags, assigns relocation slices, then converts wasm symbols into lld `Symbol` objects. Shared objects add exported shared symbols only. Bitcode parsing creates placeholder defined/undefined symbols from LTO symbol metadata. Stub files parse `#STUB` dependency lines.

## Dependencies
This file depends on `Config`, `InputChunks`, `InputElement`, `OutputSegment`, `SymbolTable`, lld reproduce support, LLVM object/bitcode/LTO APIs, wasm binary definitions, profile metadata naming, paths, tar writer, and memory buffers.

## Integration Points
`Driver.cpp` creates `InputFile` objects and sends them to `SymbolTable::addFile()`. `SymbolTable` calls parse or parseLazy depending on archive/lazy state. `InputChunks.cpp` calls `ObjFile` relocation translation methods. `Relocations.cpp` uses object type maps and symbol arrays. `LTO.cpp` produces native object buffers that are fed back through `createObjectFile()`.

## Risks
Object parsing encodes many compatibility rules: wasm32/wasm64 mismatches, older TLS naming conventions, COMDAT discard fallback to undefined symbols, MVP indirect table synthesis, bitcode archive member name uniqueness, and debug/custom merge heuristics. Relocation value calculation must return tombstones for non-live debug references and handle PIC, undefined, shared, TLS, table, and section-symbol cases correctly.

## Test/Build Signals
Signals include tests for wasm magic dispatch, shared object symbol import, static-link rejection of shared objects, COMDAT selection, archive lazy extraction, bitcode LTO parsing, ThinLTO suffix replacement, MVP table imports, TLS relocation/addressing, mergeable debug string custom sections, and malformed stub files or non-wasm bitcode targets.
