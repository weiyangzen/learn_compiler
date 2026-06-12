# Research: sources/linux/lib/xz/xz_dec_lzma2.c

## Purpose
`xz_dec_lzma2.c` implements the raw LZMA2 decoder used inside XZ blocks and, when configured, the MicroLZMA API. It handles dictionary management, range decoding, LZMA probability models, LZMA2 chunk framing, memory modes, and partial-buffer operation.

## Important APIs and Data Structures
- `struct dictionary` stores the history buffer, write positions, size limits, allocation size, and XZ mode.
- `struct rc_dec` stores range decoder state and input cursor limits.
- `struct lzma_dec` contains repeat distances, LZMA state, properties, and all probability arrays.
- `struct lzma2_dec` tracks the LZMA2 chunk sequence, compressed/uncompressed sizes, reset requirements, and optional MicroLZMA strictness.
- Public internal APIs: `xz_dec_lzma2_create()`, `xz_dec_lzma2_reset()`, `xz_dec_lzma2_run()`, and `xz_dec_lzma2_end()`.
- Optional MicroLZMA APIs: `xz_dec_microlzma_alloc()`, `xz_dec_microlzma_reset()`, `xz_dec_microlzma_run()`, and `xz_dec_microlzma_end()`.

## Control Flow
`xz_dec_lzma2_reset()` decodes the LZMA2 dictionary property, checks memory limits, allocates or reuses the dictionary, and sets the control-byte sequence. `xz_dec_lzma2_run()` reads LZMA2 control bytes, validates required dictionary/property resets, parses uncompressed and compressed chunk sizes, copies uncompressed chunks directly, or initializes the range decoder and enters `SEQ_LZMA_RUN` for compressed chunks.

LZMA decoding uses `lzma_main()` to loop over symbols while dictionary space and safe input remain. Each symbol is either a literal, a new match, or a repeated match; matches copy from prior dictionary bytes through `dict_repeat()`. `lzma2_lzma()` protects the range decoder's look-ahead assumptions by switching between caller input and a temporary buffer. `dict_flush()` moves decoded bytes to the caller in multi-call modes or advances positions in single-call mode.

## Dependencies
The file depends on `xz_private.h` for allocation and mode macros and on `xz_lzma2.h` for range-coder constants, LZMA state transitions, length/distance constants, and probability table sizes. It uses `vmalloc()`/`vfree()` for dictionary buffers in multi-call modes.

## Integration Points
`xz_dec_stream.c` calls the LZMA2 APIs after parsing an XZ block header. `xz_dec_bcj.c` can wrap this decoder when a BCJ filter is active. `xz_dec_syms.c` exports the public MicroLZMA APIs when configured.

## Risks
- Dictionary bounds are security-critical; invalid distances, oversized dictionaries, or wrap mistakes can corrupt memory or accept corrupt streams.
- Range decoder input limits are subtle because the core decoder intentionally reads ahead for speed.
- Single-call mode uses the caller's output buffer as dictionary storage, so error handling must rewind positions at higher layers.
- MicroLZMA omits normal XZ container checks and relies on caller-provided sizes.
- The subset source shows duplicated comment fragments, which should be treated as a build-quality signal.

## Test/Build Signals
- Tests should decode valid LZMA2 streams in `XZ_SINGLE`, `XZ_PREALLOC`, and `XZ_DYNALLOC`, with small input/output chunks, uncompressed chunks, property resets, dictionary resets, and memory-limit failures.
- Corruption tests should cover invalid control bytes, missing resets, bad properties, invalid distances, trailing compressed bytes, unfinished range coder state, and oversized dictionaries.
- MicroLZMA tests should cover exact and non-exact uncompressed sizes, small output buffers, invalid compressed sizes, and dictionary-size boundary checks.
