# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_lzw.h

## Purpose
This header implements generic Lempel-Ziv-Welch encoding and decoding for sanitizer code that needs lightweight in-runtime compression without pulling in external libraries.

## Important APIs/data structures
- `using LzwCodeType = u32`
- `template <class T, class ItIn, class ItOut> ItOut LzwEncode(...)`
- `template <class T, class ItIn, class ItOut> ItOut LzwDecode(...)`
- Encoder dictionary:
  - `Substring = DenseMapPair<LzwCodeType, T>`
  - `DenseMap<Substring, LzwCodeType> prefix_to_code`
  - `InternalMmapVector<T> dict_len1`
- Decoder dictionary:
  - `InternalMmapVector<T> dict_len1`
  - `InternalMmapVector<DenseMapPair<ItOut, ItOut>> code_to_substr`

## Control flow
- Encoding first collects all distinct single-symbol values, sorts them, writes the dictionary size and dictionary contents to the output, then runs the main LZW loop over `(prefix code, next symbol)` pairs.
- When a longer substring is seen for the first time, the encoder emits the code for the previous match and inserts the new substring into the dictionary.
- Decoding reads the initial single-symbol dictionary, then reconstructs larger substrings lazily by storing output iterator ranges for emitted substrings.
- The decoder handles the classic LZW "code not yet in dictionary" case by replaying the previous substring and appending its first symbol.

## Dependencies
- `sanitizer_dense_map.h` for `DenseMap`, `DenseMapInfo`, and `DenseMapPair`.
- Sanitizer utility types and algorithms such as `InternalMmapVector`, `Sort`, `Min`, `CHECK_EQ`.
- Iterator-based input/output model supplied by callers.

## Integration points
- Can be instantiated for different symbol types `T`, not just bytes.
- Fits sanitizer runtime constraints by using internal containers instead of the standard library.
- The serialized format begins with the sorted single-symbol dictionary, so any consumer must decode with this exact layout.

## Risks
- The code assumes the output iterator range captured during decode remains valid for subsequent dictionary references; callers must use stable output storage.
- Dictionary growth is unbounded for the input stream and may consume meaningful runtime memory on pathological inputs.
- Comments and code contain minor typos, but the algorithmic structure is clear; maintenance still requires careful LZW knowledge.

## Test/build signals
- Header-only templates gain confidence from successful instantiation with sanitizer containers and iterator types.
- `CHECK_EQ` validates encoder dictionary invariants.
- The special-case decode branch is the main algorithmic edge case that should be exercised by downstream tests, though no direct tests are present here.
