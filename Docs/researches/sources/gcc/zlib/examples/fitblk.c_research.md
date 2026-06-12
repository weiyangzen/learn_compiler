# Research: sources/gcc/zlib/examples/fitblk.c

## Purpose
`fitblk.c` is a command-line example that compresses stdin into an output stream that fits within a requested byte budget, using a three-pass compress/decompress/recompress strategy to approximate the target size closely.

## Important APIs/Data Structures
- Helper functions:
  - `quit()` for fatal reporting.
  - `partcompress()` for first-pass compression from `FILE *` into a `z_stream`.
  - `recompress()` for inflate-then-deflate transfer between two `z_stream` objects.
- Constants:
  - `RAWLEN` intermediate uncompressed buffer size.
  - `EXCESS` empirical overage allowance for the first two passes.
  - `MARGIN` reserve space to ensure the final stream can terminate.
- Uses two `z_stream` instances: `def` for compression, `inf` for decompression.

## Control Flow
- `main()` parses one required numeric argument, the desired output block size.
- It allocates `blk` and initializes `deflate`.
- First pass: `partcompress()` compresses stdin into `blk` until either input ends or the `size + EXCESS` buffer fills.
- If all input fits early enough, the program writes the resulting stream directly and exits.
- Otherwise it initializes `inflate`, resets `deflate`, and performs:
  - second pass: `recompress()` on the oversized first-pass stream into `tmp`;
  - third pass: `recompress()` on only the prefix `size - MARGIN` of `tmp` into the final `blk`, expecting `Z_STREAM_END`.
- Finally it writes the fitted block and reports unused bytes and consumed input.

## Dependencies
- Public zlib interface via `zlib.h`.
- Standard C headers: `stdio.h`, `stdlib.h`, `assert.h`.
- Reads from `stdin`, writes compressed output to `stdout`, and progress information to `stderr`.

## Integration Points
- Demonstrates incremental use of `deflate()`, `inflate()`, `deflateReset()`, and `inflateReset()`.
- Depends on zlib stream determinism across recompression passes to make size prediction workable.

## Risks
- The sizing method is heuristic; `EXCESS` and `MARGIN` are empirical constants, and the assertion documents that `MARGIN` must be large enough for completion.
- The tool assumes valid internal behavior from recompressing truncated compressed prefixes produced in prior passes.
- Errors mostly abort immediately; it is an example utility, not a robust library component.

## Test/Build Signals
- Provides build coverage for basic deflate/inflate/reset APIs.
- Runtime behavior is a useful signal for regressions in stream completion, deterministic recompression, or buffer-boundary handling.
