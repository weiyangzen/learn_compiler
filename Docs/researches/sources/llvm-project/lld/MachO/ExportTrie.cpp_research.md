# Research: sources/llvm-project/lld/MachO/ExportTrie.cpp

## Purpose
Implements Mach-O export trie serialization and parsing. The trie compactly stores exported symbol names by sharing prefixes and emitting terminal export metadata at symbol nodes.

## Important APIs and Data Structures
Internal `Edge` stores a substring and child node. `ExportInfo` derives address, flags, and ordinal from a `Symbol`. `TrieNode` stores outgoing edges, optional export info, and a converging serialized offset. `TrieBuilder` allocates nodes, builds the radix trie, computes offsets, and serializes. `TrieParser` recursively walks serialized bytes and detects cycles.

## Control Flow
`TrieBuilder::sortAndBuild()` performs a three-way radix quicksort over symbol names, creating nodes when prefixes diverge or symbols terminate. `build()` creates the root and repeatedly calls `updateOffset()` until ULEB128 offset sizes stabilize. `writeTo()` emits terminal data, child count, edge strings, and child offsets. `parseTrie()` starts a recursive parse, decodes terminal sizes/flags, invokes the callback for terminal nodes, and follows child offsets while tracking visited offsets.

## Dependencies
Uses `ExportTrie.h`, `Symbols.h`, Mach-O export flags, LLD diagnostics, and LLVM ULEB128 helpers. Symbol subclasses `Defined` and `DylibSymbol` determine absolute and reexport flags.

## Integration Points
The export trie is used by the linkedit writer for dynamic exports and by input parsing for existing dylib exports. Driver export/unexport options and dylib reexport metadata influence which symbols carry terminal info.

## Risks
Stub-and-resolver and aliased reexports are noted TODOs. The writer asserts fewer than 256 child edges. Parser bounds checks are partial; malformed strings rely on `strnlen` with remaining size and child offsets are checked for outside-section and loop cases. Offset convergence must run to a fixed point before writing.

## Test and Build Signals
Tests should cover prefix sharing, empty tries, weak definitions, TLV symbols, absolute symbols, reexports with ordinals, malformed child offsets, recursive loops, and byte-size changes from large ULEB128 offsets.
