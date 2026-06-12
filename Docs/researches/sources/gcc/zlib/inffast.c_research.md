# Research: sources/gcc/zlib/inffast.c

## Purpose
This file contains the hot-path literal/length/distance decoder used when inflate has enough buffered input and output space to avoid frequent boundary checks.

## Important APIs/Data Structures
- `inflate_fast(z_streamp strm, unsigned start)` is the only exported internal routine.
- It consumes `struct inflate_state` fields such as `lencode`, `distcode`, `window`, `wsize`, `whave`, `wnext`, `hold`, and `bits`.
- Huffman table entries use the `code` structure from `inftrees.h`.

## Control Flow
The function copies stream and state fields into locals, then loops decoding literal/length codes and distance codes directly from the bit buffer. Literal entries emit one byte; length entries decode extra bits, then decode a distance entry and copy from either recent output or the saved sliding window. It exits when it reaches an end-of-block code, detects an invalid distance/code, or no longer has the six bytes of input and 258 bytes of output space required by its entry assumptions, then writes updated locals back into `strm` and `inflate_state`.

## Dependencies
- Internal headers `zutil.h`, `inftrees.h`, `inflate.h`, and `inffast.h`.
- Build-time flags like `ASMINF`, `INFLATE_STRICT`, and `INFLATE_ALLOW_INVALID_DISTANCE_TOOFAR_ARRR` alter behavior or replace the C implementation.

## Integration Points
Both `inflate.c` and `infback.c` call this function from their `LEN` states when buffer preconditions are met. It is purely internal and exists to concentrate most decompression CPU time in a heavily optimized loop.

## Risks
- This code relies on tight invariants documented in the header comment; callers must not enter it with insufficient input/output slack.
- Copy logic spans current output and circular window regions, so correctness around overlap and wraparound is subtle.
- Because it is performance-critical, readability is deliberately sacrificed, making maintenance errors more likely.

## Test/Build Signals
- The extensive comment documents exact entry assumptions and expected exit modes.
- `ASMINF` support indicates this file is also a replacement point for architecture-specific optimized implementations.
