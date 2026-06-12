# Research: sources/llvm-project/clang-tools-extra/clangd/index/Serialization.cpp

## Purpose
Implements binary RIFF serialization/deserialization of clangd index data and loading serialized index files into `MemIndex` or `Dex`. It also dispatches YAML serialization/parsing to another compilation unit.

## Important APIs/data structures
`Reader` provides bounds-checked byte, varint, string, and ID consumption. `StringTableOut` and `StringTableIn` implement interned string tables with optional zlib compression. Encoding helpers cover `SymbolLocation`, include graph nodes, symbols, refs, relations, and compile commands. RIFF chunks include `meta`, `stri`, `symb`, optional `refs`, `rela`, `srcs`, and `cmdl`.

## Control flow
Writing interns all strings from symbols, refs, sources, and commands, emits a versioned RIFF file, then writes compact binary sections. Reading verifies RIFF type and version, loads the string table, reconstructs each optional section, and returns `IndexFileIn`. `readIndexFile()` distinguishes RIFF from YAML. `loadIndex()` reads a file, parses slabs, builds the requested index, and logs counts.

## Dependencies
Depends on `RIFF`, `Headers`, `MemIndex`, `dex::Dex`, symbol/location/origin types, LLVM compression/endian/error/memory-buffer APIs, and compile-command types.

## Integration points
Used by background/static index persistence and by `FileIndex` sharding through `IndexFileIn`/`IndexFileOut`. `loadIndex()` is the bridge from on-disk index to queryable `SymbolIndex`.

## Risks
The binary format rejects non-current versions (`Version = 20`), so any breaking change must bump and invalidate stored data. Compressed string tables require zlib. The writer asserts that symbols exist, so symbol-less files are unsupported in RIFF writing.

## Test/build signals
Tests should cover RIFF round trips, malformed/truncated chunks, version mismatch, zlib and no-zlib paths, optional section absence, command-line serialization, and Dex/MemIndex loading.
