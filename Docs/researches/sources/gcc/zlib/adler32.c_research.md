# Research: sources/gcc/zlib/adler32.c

## Purpose
`adler32.c` implements zlib's Adler-32 checksum routines for in-memory byte streams and checksum combination across concatenated data segments. It provides both the main incremental checksum path and the helper used to merge two already-computed checksums without rescanning the second byte range.

## Important APIs/data structures
- `uLong ZEXPORT adler32_z(uLong adler, const Bytef *buf, z_size_t len)` is the primary implementation for modern size types.
- `uLong ZEXPORT adler32(uLong adler, const Bytef *buf, uInt len)` is a compatibility wrapper that forwards to `adler32_z`.
- `uLong ZEXPORT adler32_combine(uLong adler1, uLong adler2, z_off_t len2)` and `adler32_combine64(...)` merge checksums for concatenated streams by delegating to `local uLong adler32_combine_(...)`.
- The main data structure is the Adler state split into two sums: low 16 bits (`adler`) and high 16 bits (`sum2`).
- Performance-critical macros include `DO1`, `DO2`, `DO4`, `DO8`, `DO16` for loop unrolling and `MOD`, `MOD28`, `MOD63` for modular reduction. Under `NO_DIVIDE`, reduction uses `CHOP`-based arithmetic instead of hardware division.
- Constants: `BASE` is 65521, the Adler modulus, and `NMAX` is 5552, the maximum block length that keeps unreduced sums within 32-bit limits.

## Control flow
- `adler32_z` begins by unpacking the incoming checksum into `adler` and `sum2`.
- It has three fast paths:
  `len == 1` handles single-byte updates with minimal branching,
  `buf == Z_NULL` returns the Adler initial value `1`,
  and `len < 16` uses a short loop followed by a bounded modulo reduction.
- For longer buffers it processes `NMAX`-sized blocks, each with a 16-byte unrolled inner loop, then reduces both sums modulo `BASE`.
- Remaining bytes are handled with another unrolled loop for 16-byte chunks plus a tail byte loop, followed by final reduction and recombination into a 32-bit checksum.
- `adler32_combine_` first rejects negative lengths with `0xffffffffUL`, reduces `len2` modulo `BASE`, and then applies the algebra for concatenating checksums without reading the underlying data.

## Dependencies
- Includes `zutil.h`, which supplies zlib type aliases (`uLong`, `Bytef`, `z_off64_t`, `z_size_t`), visibility macros like `ZEXPORT`, and `Z_NULL`.
- No heap allocation, I/O, or external state; all computation is local arithmetic on caller-provided buffers and lengths.
- Compile-time behavior depends on whether `NO_DIVIDE` is defined for targets where division is expensive or unavailable in hardware.

## Integration points
- Used across zlib wherever an Adler-32 checksum is needed, especially deflate/inflate wrappers and stream APIs that expose or consume zlib-format checksums.
- `adler32_combine` is important for higher-level flows that process input in independent chunks and later stitch results together.
- The exported wrapper pair preserves ABI compatibility across older zlib callers that use `uInt` lengths and newer internal callers that use `z_size_t`.

## Risks
- Correctness depends on the arithmetic invariants behind `NMAX`, modular reductions, and the checksum-combination formula; small edits can silently corrupt checksums.
- The `NO_DIVIDE` path is architecture-specific optimization logic with more subtle integer manipulations than the `% BASE` path.
- The combine helper intentionally returns `0xffffffffUL` for negative lengths as a debugging clue rather than a recoverable API error, so callers must validate lengths upstream if that sentinel is unsafe for them.
- Unrolled macros improve speed but make debugging and stepwise reasoning harder than a simple loop implementation.

## Test/build signals
- Exported symbols and compatibility wrappers suggest these routines are part of zlib's stable public surface and likely exercised by any checksum-aware regression tests.
- The implementation is self-checking only through comments and invariants; there are no assertions in the file.
- Build sensitivity is low: a single include dependency (`zutil.h`) and optional `NO_DIVIDE` define, with no platform-specific linker requirements.
- The Amiga makefiles in this subset list `adler32.o` as a library object, confirming it is built into standard zlib archives on non-Unix targets as well.
