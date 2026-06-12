# Research: sources/gcc/zlib/examples/gznorm.c

## Purpose
This example rewrites a gzip byte stream into a canonical single-member gzip stream without recompressing payload data. It is a structural normalizer: it strips per-member header variability, merges multiple members, preserves the effective uncompressed content, and emits a deterministic trailer.

## Important APIs/Data Structures
- `gzip_normalize(FILE *in, FILE *out, char **err)` owns the end-to-end transformation.
- `aprintf()` builds allocated error strings used by the `BYE(...)` macro.
- A local `z_stream` is driven with `inflateInit2(..., 15 + 16)`, `inflate(..., Z_BLOCK)`, `inflateReset()`, and `inflateEnd()`.
- The local state machine `BETWEEN/HEAD/BLOCK/TAIL` tracks where the current consumed bytes belong in the gzip member structure.
- `crc`, `len`, `buf`, and `num` accumulate cross-member trailer values and partially shifted deflate bits.

## Control Flow
The function writes a fixed ten-byte gzip header first, then repeatedly reads `CHUNK`-sized input blocks and drives `inflate(..., Z_BLOCK)` until a gzip component boundary is reached. In `HEAD`, consumed header bytes are discarded. In `BLOCK`, processed deflate bytes are copied to output while clearing each block's final-bit, re-aligning stored blocks, and deleting trailing empty fixed blocks when present. In `TAIL`, eight trailer bytes are accumulated to combine per-member CRCs with `crc32_combine()` and sum uncompressed lengths. After EOF, the function verifies it ended between members, emits the remaining bit buffer plus a terminating empty fixed block, then writes the synthesized trailer.

## Dependencies
- Standard I/O and allocation headers for buffered file handling and error reporting.
- `zlib.h` for inflate primitives, `z_stream`, `crc32_combine`, and return codes.
- Platform-specific `setmode()` handling is enabled for DOS/OS2/Windows/Cygwin builds to avoid text-mode translation.

## Integration Points
This program is self-contained and integrates only through `stdin`/`stdout` plus the public zlib inflate API. Its logic depends on `strm.data_type` details exposed by `inflate(..., Z_BLOCK)` to distinguish header completion, block boundaries, and end-of-stream pad bits. That makes it an example for advanced stream surgery rather than a generic wrapper around `gz*` helpers.

## Risks
- The implementation is intentionally coupled to `inflate()` block-boundary semantics and `data_type` bit meanings; a zlib-compatible clone that diverges there could break normalization.
- Length accounting uses `unsigned long` for emitted trailer fields and explicit overflow checks for `memb`; extremely large streams still rely on modulo-2^32 gzip trailer semantics.
- I/O is streamed, but bit-buffer rewriting is subtle: mistakes around stored-block alignment or last-block handling would produce structurally valid yet semantically wrong gzip output.

## Test/Build Signals
- The file has a standalone `main()` and is intended to build as an example executable.
- It uses `SET_BINARY_MODE(stdin/stdout)` for cross-platform pipeline testing.
- No in-file assertions or test harness are present; validation is primarily successful round-tripping through external gzip/zlib tools.
