# Research: sources/linux/lib/xz/xz_dec_bcj.c

## Purpose
`xz_dec_bcj.c` implements optional XZ Branch/Call/Jump filters that convert relative branch targets back while decoding executable data. These filters sit between the LZMA2 decoder and the caller's output buffer.

## Important APIs and Data Structures
- `struct xz_dec_bcj` tracks filter type, downstream return status, single-call mode, absolute output position, x86 state, saved output buffer fields, and a small temporary buffer.
- Filter implementations include x86, PowerPC, ARM, ARM-Thumb, SPARC, ARM64, and RISC-V variants when their compile-time macros are enabled.
- `xz_dec_bcj_create(single_call)` allocates filter state.
- `xz_dec_bcj_reset(s, id)` validates the XZ filter ID and resets state.
- `xz_dec_bcj_run(s, lzma2, b)` runs LZMA2, applies the selected BCJ transform, buffers look-ahead bytes, and returns XZ status.

## Control Flow
`xz_dec_bcj_run()` first flushes already-filtered temporary data to the caller. It then copies any pending unfiltered bytes into output, calls `xz_dec_lzma2_run()`, applies `bcj_apply()` to the new bytes, and stores unfilterable tail bytes back into `temp`. If needed, it temporarily redirects `b->out` into `temp.buf` to gather enough look-ahead bytes, applies the filter there, then flushes filtered bytes. When LZMA2 reaches `XZ_STREAM_END`, remaining tail bytes are considered intentionally unfiltered and can be released.

## Dependencies
The file depends on `xz_private.h` for XZ status codes, allocation, unaligned helpers, `min_t()`, and compile-time BCJ feature macros derived from Kconfig. It calls the LZMA2 decoder through `xz_dec_lzma2_run()`.

## Integration Points
`xz_dec_stream.c` activates this layer when a block header declares two filters and the first is a supported BCJ filter. The Makefile includes this object only when `CONFIG_XZ_DEC_BCJ` is selected.

## Risks
- BCJ transforms are architecture-specific bit manipulations; a small endian, alignment, or position bug corrupts output silently until checksum validation fails.
- Buffering is subtle because some filters need look-ahead bytes and multi-call decoding may split instructions across calls.
- Unsupported filter IDs or custom start offsets must return `XZ_OPTIONS_ERROR`.
- The subset source shows duplicated fragments in comments/conditions, which should be treated as a compile-risk signal.

## Test/Build Signals
- Build should cover each BCJ config macro independently and all filters together.
- Tests should decode XZ streams with each supported BCJ filter, split input/output at every small boundary, compare with known-good decompression, and verify unsupported IDs return `XZ_OPTIONS_ERROR`.
