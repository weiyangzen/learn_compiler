# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_lzw.h

## Purpose
`sanitizer_lzw.h` provides template Lempel-Ziv-Welch encode/decode helpers for sanitizer runtime data. The implementation is generic over element type and iterator types and uses sanitizer internal containers.

## Important APIs/Data Structures
- `LzwCodeType` is `u32`.
- `LzwEncode<T, ItIn, ItOut>` emits an initial sorted dictionary of unique single elements followed by LZW codes.
- `LzwDecode<T, ItIn, ItOut>` reconstructs the original stream from that dictionary and code sequence.
- The encoder uses `DenseMap<detail::DenseMapPair<LzwCodeType, T>, LzwCodeType>` to map `(prefix code, next element)` substrings to codes.
- The decoder uses `InternalMmapVector<T>` for one-element dictionary entries and `InternalMmapVector<DenseMapPair<ItOut, ItOut>>` for longer substrings represented by output iterator ranges.

## Control Flow
Encoding first scans the input to collect unique symbols with a sentinel prefix, sorts them to stabilize low codes, writes the dictionary size and symbols, then runs the LZW loop. On each unseen extension, it emits the current match code, inserts the extended substring, and resets to the single-symbol match. Decoding reads the dictionary, copies the first code, then for each subsequent code either copies an existing substring or handles the standard LZW "code not yet in dictionary" case by emitting the previous substring plus its first element. After each emitted code it adds the corresponding new substring range.

## Dependencies
The header depends on `sanitizer_dense_map.h`, `InternalMmapVector`, sanitizer sorting helpers, `DenseMapInfo`, and `CHECK_EQ`. It requires output iterators that support dereference assignment, increment, subtraction, and range iteration for decoded output.

## Integration Points
This utility can compress sanitizer metadata or trace-like sequences without using libc containers. Its use of sanitizer internal allocation makes it suitable inside runtime code where standard library use is undesirable.

## Risks
The decoder trusts encoded input and can index `code_to_substr` with invalid codes if the stream is corrupt. The iterator requirements are stronger than ordinary output iterators because the decoder stores and subtracts output positions. Large or adversarial inputs can grow dictionaries significantly. The dictionary format is custom and must remain paired between encoder and decoder.

## Test/Build Signals
Tests should round-trip empty input, single-symbol input, repeated patterns, all-unique data, and streams that trigger the special LZW missing-code case. Fuzzing malformed code streams is useful if this ever consumes untrusted data. Template build coverage should include small scalar element types and larger comparable element types.
