# Research: sources/linux/lib/xz/xz_dec_stream.c

## Purpose
`xz_dec_stream.c` implements the `.xz` container decoder around raw LZMA2 and optional BCJ filters. It validates stream headers/footers, block headers, block padding, checksums, index records, and exposes the main `xz_dec_*` lifecycle and decode APIs.

## Important APIs and Data Structures
- `struct xz_dec_hash` stores unpadded size, uncompressed size, and CRC32 for block/index comparison.
- `struct xz_dec` stores the main sequence state, VLI parser state, CRC state, check type, mode, block header fields, observed block sizes, index verification data, temporary header/footer buffer, LZMA2 decoder, and optional BCJ decoder.
- Public APIs: `xz_dec_init()`, `xz_dec_reset()`, `xz_dec_run()`, and `xz_dec_end()`.
- Internal helpers include `fill_temp()`, `dec_vli()`, `dec_block()`, `dec_index()`, `crc32_validate()`, `dec_stream_header()`, `dec_stream_footer()`, `dec_block_header()`, and `dec_main()`.

## Control Flow
The top-level `dec_main()` state machine begins with the 12-byte stream header, then repeatedly decodes block headers, decompresses block data through LZMA2 or BCJ+LZMA2, validates block padding and block check fields, and moves to the index when a zero block-header-size byte is seen. Index decoding verifies the number of records and hashes of unpadded/uncompressed sizes against data collected during block decoding. Finally, footer validation checks magic bytes, footer CRC, backward size, and check type.

`xz_dec_run()` wraps `dec_main()` for single-call and multi-call behavior. In single-call mode it resets state for each call and rewinds input/output positions on failure. In multi-call mode it detects two consecutive no-progress calls and returns `XZ_BUF_ERROR` to prevent infinite retry loops.

## Dependencies
The file depends on `xz_private.h` for decoder mode and subdecoder APIs, and on `xz_stream.h` for XZ container constants, VLI limits, check IDs, and `xz_crc32()`. It conditionally depends on BCJ support and optional acceptance of unsupported check types.

## Integration Points
This is the central implementation behind the exported XZ decompressor symbols in `xz_dec_syms.c`. `xz_dec_test.c` drives it through the public `linux/xz.h` API. Kconfig and Makefile selections determine whether BCJ and MicroLZMA-related components are compiled.

## Risks
- Container validation is stateful and incremental; any missed state reset can accept corrupt data or reject valid multi-call streams.
- VLI parsing rejects non-minimal encodings and has overflow-sensitive limits.
- Unsupported integrity checks are either hard errors or warnings depending on compile-time configuration.
- Single-call mode rewind semantics must remain aligned with BCJ/LZMA2 buffering.
- The subset source shows a duplicated `case SEQ_STREAM_HEADER:` fragment, which should be treated as a compile-risk signal.

## Test/Build Signals
- Tests should decode valid XZ streams with no check and CRC32 check, zero blocks, multiple blocks, block sizes present/absent, and varying input/output chunk sizes.
- Negative tests should cover bad magic, header/footer CRC mismatch, unsupported check IDs, invalid block flags, unsupported filters, bad padding, index count/hash mismatch, backward-size mismatch, and truncated input triggering `XZ_BUF_ERROR`.
