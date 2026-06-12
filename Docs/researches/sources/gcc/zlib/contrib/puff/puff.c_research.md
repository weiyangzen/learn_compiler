# Research: sources/gcc/zlib/contrib/puff/puff.c

## Purpose
Implements `puff()`, a compact reference-style Deflate decompressor intended for clarity and small size rather than peak throughput. It serves both as executable inflate logic and as a readable specification supplement for RFC 1951.

## Important APIs/data structures
- `struct state`: central decode state containing input/output buffers, counts, bit accumulator, and `jmp_buf` for out-of-input error unwinding.
- `struct huffman`: decode tables represented as counts per bit length plus symbols in canonical order.
- Bit/input helpers: `bits()`, `stored()`, `decode()`.
- Huffman construction and block handlers: `construct()`, `codes()`, `fixed()`, `dynamic()`.
- Public API: `int puff(unsigned char *dest, unsigned long *destlen, const unsigned char *source, unsigned long *sourcelen)`.
- Uses `NIL` from `puff.h` to support scan-only mode where output bytes are counted but not materialized.

## Control flow
- `puff()` initializes a `state`, installs `setjmp()` recovery for input underruns, and then iterates across Deflate blocks until the final-block bit is seen.
- For each block it reads the final flag and block type, then dispatches to `stored()`, `fixed()`, or `dynamic()`.
- `stored()` byte-aligns the bitstream, validates the stored length and its complement, and either copies literal bytes to output or only advances counters in scan mode.
- `fixed()` lazily builds one-time static Huffman tables for the fixed-code block type, then delegates to `codes()`.
- `dynamic()` reads code-length counts, constructs the code-length Huffman table, expands literal/length and distance code lengths, validates incomplete-code corner cases, and then delegates to `codes()`.
- `codes()` repeatedly decodes symbols: literals write one byte, length symbols decode extra bits and a distance symbol, then perform overlapped copy-back into the output buffer until the end-of-block symbol `256` is reached.
- On return, `puff()` updates `*destlen` and `*sourcelen` with produced/consumed byte counts, making both successful and failing runs debuggable.

## Dependencies
- Includes only standard `setjmp.h` and local `puff.h`.
- Uses no heap allocation; all decode tables and temporary arrays are stack allocated.
- Does not depend on zlib proper, which is why it can act as a compact standalone inflate implementation.

## Integration points
- Exposes the `puff()` API declared in `puff.h`.
- Used by `pufftest.c`, and exercised by the `contrib/puff/Makefile` coverage targets.
- Provides a low-footprint alternative to `inflate()` that can be embedded where full zlib is too large.

## Risks
- `fixed()` performs one-time static table initialization using a `virgin` flag and comments that it “may not be thread safe”.
- Error handling relies on numeric return codes and `longjmp()`, which is compact but can be harder for callers to integrate into structured error systems.
- The implementation prioritizes clarity over speed; it is explicitly slower than zlib's production `inflate()`.
- Distance validation can be compiled in a permissive mode with `INFLATE_ALLOW_INVALID_DISTANCE_TOOFAR_ARRR`, changing safety semantics.

## Test/build signals
- `contrib/puff/Makefile` provides dedicated smoke and full-coverage targets for this file.
- `pufftest.c` demonstrates both scan-only and materialized-output usage patterns.
- The long internal comments and explicit error codes are themselves a maintenance signal that this file is treated as a specification-oriented implementation, not just an optimized black box.
