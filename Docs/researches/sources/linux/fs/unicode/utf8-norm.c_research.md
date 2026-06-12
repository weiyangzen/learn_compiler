# Research: sources/linux/fs/unicode/utf8-norm.c

## Purpose
This file implements the low-level UTF-8 validation, trie lookup, normalization length calculation, cursor initialization, byte-by-byte normalized output, version support checks, canonical combining class ordering, decomposition handling, and algorithmic Hangul decomposition.

## Important APIs/Data Structures
Public/internal APIs are `utf8version_is_supported()`, `utf8nlen()`, `utf8ncursor()`, and `utf8byte()`. Internal data concepts include compact `utf8trie_t` nodes, embedded `utf8leaf_t` leaves, leaf generation and canonical combining class fields, `DECOMPOSE` leaves, `HANGUL` markers, and the caller-visible `struct utf8cursor` declared in `utf8n.h`.

## Control Flow
`utf8version_is_supported()` scans the age table for an exact version. `utf8nlookup()` walks the compact trie from the selected normalization table offset, consuming bytes when node flags require it, branching on tested bits, and returning a leaf only for valid UTF-8 Unicode sequences. Hangul syllable leaves with the special marker are expanded on demand by `utf8hangul()` into a small synthetic leaf.

`utf8nlen()` walks input up to a byte limit and sums the byte length of normalized output, using decomposition string length when a leaf decomposes and the original UTF-8 sequence length when a character is too new for the selected table. `utf8ncursor()` initializes all cursor state and rejects null input or a leading continuation byte. `utf8byte()` is the main state machine: it emits continuation bytes directly, looks up new characters, substitutes decompositions, ignores empty decompositions, and repeatedly scans spans between stoppers to emit combining marks in canonical combining class order.

## Dependencies
The file depends on `utf8n.h`, which supplies `struct unicode_map`, `struct utf8data_table`, normalization enum types, and cursor declarations. It consumes generated table data through `um->tables`, `um->ntab[]`, and age-table entries.

## Integration Points
`utf8-core.c` builds validation, comparison, casefolding, hashing, and normalization APIs on this cursor. KUnit tests directly exercise these functions. The generated table layout from `mkutf8data.c` must exactly match the node/leaf constants and traversal code here.

## Risks
The trie decoder is compact and bit-level; any mismatch with generated data corrupts validation and normalization. Cursor logic is subtle because decompositions do not consume original input length, while original characters do. Repeated scanning for canonical combining class order depends on stopper handling and `nccc` transitions. Version filtering treats too-new characters as non-decomposed with CCC zero, which consumers must understand.

## Test/Build Signals
Build signals include matching constants with generated `utf8data.c` and conditional symbol exports for modular KUnit tests. Runtime signals include KUnit NFDI/NFDICF vectors, invalid UTF-8 rejection, Hangul decomposition cases, default-ignorable empty decompositions, canonical combining mark reordering, and version-specific behavior.
