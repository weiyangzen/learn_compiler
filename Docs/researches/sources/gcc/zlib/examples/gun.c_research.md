# Research: sources/gcc/zlib/examples/gun.c

## Purpose
`gun.c` is a standalone decompressor example that implements gunzip-like behavior using `inflateBack()` for gzip streams and a custom LZW decoder for Unix `compress` streams. It supports concatenated gzip members, test-only mode, metadata preservation, and suffix-based output naming.

## Important APIs/Data Structures
- Input/output callback state:
  - `struct ind` for buffered input file state consumed by `in()`.
  - `struct outd` for output descriptor, CRC, and output-length tracking used by `out()`.
- Callback helpers: `in()` and `out()` match the `inflateBack()` callback model.
- Global buffers and tables: `inbuf`, `outbuf`, `prefix`, `suffix`, `match`.
- Decompression engines:
  - `lunpipe()` for Unix `compress`/LZW streams.
  - `gunpipe()` for gzip stream parsing and `inflateBack()` decompression.
- File orchestration helpers: `copymeta()`, `gunzip()`.

## Control Flow
- `main()` initializes one reusable `inflateBack` state and parses `-h` or `-t`.
- For each file, it derives an output name by stripping accepted gzip/compress suffixes unless in test mode.
- `gunzip()` opens input/output files, invokes `gunpipe()`, then interprets zlib-style status codes into user-facing behavior: delete input on success, remove partial output on failure, warn on trailing garbage, abort on out-of-memory.
- `gunpipe()` loops over concatenated streams:
  - scans magic bytes;
  - dispatches to `lunpipe()` for `compress` headers;
  - otherwise parses gzip headers, including optional fields;
  - sets up CRC/length accounting and runs `inflateBack()`;
  - validates the gzip trailer and either continues to the next member or stops on junk/error.
- `lunpipe()` implements an in-process LZW decoder with dynamic code-width growth, clear-code handling, and reverse-string reconstruction using `prefix`/`suffix`.

## Dependencies
- Public zlib APIs: `inflateBackInit()`, `inflateBack()`, `inflateBackEnd()`, `crc32()`.
- POSIX file and metadata APIs: `open`, `read`, `write`, `close`, `chmod`, `chown`, `unlink`, `stat`, `utime`.
- Standard C headers for strings, errors, and I/O.

## Integration Points
- Exercises zlib's `inflateBack()` low-level callback API rather than the simpler `inflate()` interface.
- Integrates gzip trailer verification with zlib CRC calculation.
- Demonstrates coexistence of zlib-based gzip handling with an unrelated custom decompressor in one tool.

## Risks
- The gzip header parsing is manual, so mistakes there can misclassify valid members or mishandle optional fields.
- `gunpipe()` distinguishes EOF, data errors, write errors, and trailing garbage partly through `strm->next_in` and `errno`; changes to those conventions could affect diagnostics.
- The LZW implementation is performance-oriented and table-heavy; corrupted input handling is careful but still subtle.
- Output-file deletion on failure is intentional and user-visible.

## Test/Build Signals
- Strong build signal for `inflateBack()` support and callback signatures.
- Runtime coverage includes concatenated gzip handling, trailer verification, gzip-header parsing, and raw I/O edge cases.
- Also serves as a regression check for portability-sensitive Unix file metadata behavior.
