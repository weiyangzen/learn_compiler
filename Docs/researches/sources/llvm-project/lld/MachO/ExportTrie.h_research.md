# Research: sources/llvm-project/lld/MachO/ExportTrie.h

## Purpose
Declares construction and parsing interfaces for the Mach-O export trie, the compressed prefix-trie representation of exported dynamic symbols.

## Important APIs and Data Structures
`TrieBuilder` owns an image base, a vector of exported `Symbol` pointers, and allocated `TrieNode`s. Public methods are `setImageBase()`, `addSymbol()`, `build()`, and `writeTo()`. `TrieEntryCallback` is a callback receiving parsed names and flags. `parseTrie()` parses serialized export trie bytes and invokes the callback.

## Control Flow
Clients add symbols to `TrieBuilder`, call `build()` to compute serialized size and node offsets, then call `writeTo()` with an output buffer. Parsing is callback-driven so dylib/input-file code can inspect exported names and flags without exposing parser internals.

## Dependencies
Includes LLVM `ArrayRef`, `STLExtras`, standard vectors, and forward declarations for `TrieNode` and `Symbol`. The implementation uses Mach-O export flags and ULEB128 utilities.

## Integration Points
Synthetic linkedit export sections use `TrieBuilder` for output. Dylib/TAPI or Mach-O input parsing can use `parseTrie()` to discover exports. Symbol visibility and reexport handling in the driver determine which symbols are added.

## Risks
`TrieBuilder` manually owns nodes and deletes them in its destructor. Callers must call `build()` before `writeTo()` so offsets have converged. Parser callbacks only receive name and flags, not full address/ordinal data in this interface.

## Test and Build Signals
Signals include export trie byte-for-byte tests, empty export tries, weak/TLV/reexport/absolute flags, parsing loop detection, and output size stability after ULEB128 offset convergence.
