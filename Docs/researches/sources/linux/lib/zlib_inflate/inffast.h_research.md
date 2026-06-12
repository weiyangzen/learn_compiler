# Research: sources/linux/lib/zlib_inflate/inffast.h

## Purpose
`inffast.h` declares the inflate fast-path decoder for use by the main inflate state machine.

## Important APIs/Data Structures
- Declares `void inflate_fast(z_streamp strm, unsigned start);`.
- Does not define data structures; it relies on `z_streamp` and `struct inflate_state` from included users.

## Control Flow
There is no control flow in the header. It enables `inflate.c` to call the optimized decoder when buffer-size preconditions are met.

## Dependencies
The declaration assumes zlib stream types are available before inclusion; `inflate.c` includes `<linux/zutil.h>` and internal headers before this header.

## Integration Points
This header is the narrow API boundary between `inflate.c` and `inffast.c`. Any signature change must be made in both files and the Makefile-built object must remain present.

## Risks
The contract is under-documented in the header itself; the full entry assumptions live in `inffast.c`. Misuse by a new caller would be unsafe unless it follows the same `have >= 6` and `left >= 258` conditions.

## Test/Build Signals
Compilation validates the declaration/definition match. Runtime fast-path coverage is visible through decompression tests with large enough buffers.
