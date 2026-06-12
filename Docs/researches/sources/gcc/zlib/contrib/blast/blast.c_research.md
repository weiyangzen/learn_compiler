# Research: sources/gcc/zlib/contrib/blast/blast.c

## Purpose
This file implements `blast()`, a standalone decompressor for PKWare's Data Compression Library format, analogous to PKWare's `explode()` and separate from zlib's native deflate/gzip paths.

## Important APIs/Data Structures
- Public entry point: `int blast(blast_in, void *, blast_out, void *, unsigned *left, unsigned char **in)`.
- Internal state: `struct state` tracks input callback state, bit buffer, `jmp_buf` for out-of-input exits, output callback state, and a 4 KiB sliding window.
- Huffman support: `struct huffman`, `construct()`, and `decode()`.
- Core helpers: `bits()` for LSB-first bit extraction and `decomp()` for format decoding.
- Test-only helpers under `#ifdef TEST`: `inf()`, `outf()`, and `main()`.

## Control Flow
`blast()` initializes callback-driven input and output state, optionally consumes caller-provided initial input bytes, and uses `setjmp`/`longjmp` so `bits()` and `decode()` can abort cleanly when input is exhausted. It then delegates to `decomp()`, returns unused input through `left`/`in`, and flushes any buffered output.

`decomp()` lazily constructs three canonical Huffman tables once in process-global static storage, parses the two-byte blast header, and then loops over literals or length/distance pairs based on a tag bit. Literal bytes either come directly from the stream or through the literal Huffman table; match copies enforce the 4 KiB window boundary and reject distances that point before emitted output. A sentinel length value terminates the stream.

## Dependencies
- Includes only standard headers plus its own interface header.
- Uses caller-supplied I/O callbacks instead of `FILE*` directly, except in the `TEST` sample program.
- Relies on fixed format tables embedded as compact bit-length arrays.

## Integration Points
- Can be embedded as a filter by any caller capable of providing `blast_in` and `blast_out` callbacks.
- Returns unused input, making it suitable for parsers that multiplex the compressed stream with trailing container data.
- The test `main()` turns it into a command-line decompression filter used by the local makefile.

## Risks
- Static one-time Huffman table initialization (`virgin`) is not thread-safe.
- Error handling uses `setjmp`/`longjmp`, which is correct here but easy to misuse if future refactors add resource ownership inside the jump scope.
- The decoder is for an obscure non-zlib format; coverage is likely much thinner than mainline inflate paths.

## Test/Build Signals
- `#ifdef TEST` provides a built-in executable harness.
- The documented sample stream expands to `"AIAIAIAIAIAIA"`, matching `test.txt`.
- Return codes distinguish input exhaustion, output callback failure, malformed headers, and invalid backreferences.
