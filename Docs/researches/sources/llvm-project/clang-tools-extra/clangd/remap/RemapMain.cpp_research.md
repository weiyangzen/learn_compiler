# Research: sources/llvm-project/clang-tools-extra/clangd/remap/RemapMain.cpp

## Purpose

Implements `clangd-remap`, a command-line tool that rewrites paths inside clangd background-index `.idx` shards.

## Important APIs and Data Structures

Important APIs include command-line options `--path-mappings`, `IndexDir`, `-j`, `--log`; helpers `remapString()`, `remapRef()`, `collectShards()`, `deriveNewFilename()`, and `remapIndexData()`; and index structures `IndexFileIn`, `SymbolSlab`, `RefSlab`, `IncludeGraph`, and compile commands.

## Control Flow

`main()` parses options, starts logging, parses path mappings, collects shards, processes them in parallel, reads each index file, derives a new shard filename from original source URIs, remaps symbols/refs/sources/compile command paths, writes the updated shard, and renames/removes files as needed.

## Dependencies

Depends on clangd URI, path mapping, index serialization, headers/include graph data, logger, LLVM command-line, filesystem, memory buffers, path utilities, and parallel runtime.

## Integration Points

Integrates with background-index storage by preserving shard naming rules and serialized index format.

## Risks

Risks include POSIX-only raw path matching, URI parse failures, partial writes during parallel processing, collisions after remapping, and stale assumptions about index serialization fields.

## Test and Build Signals

Signals are tool build success plus integration tests that remap sample shard directories, verify renamed shard filenames, and re-read serialized index contents.
