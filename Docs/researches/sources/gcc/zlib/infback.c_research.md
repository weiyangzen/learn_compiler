# Research: sources/gcc/zlib/infback.c

## Purpose
This file implements the callback-oriented `inflateBack*` API, which lets callers supply input and output through function pointers and reuse a caller-provided sliding window as the output buffer.

## Important APIs/Data Structures
- `inflateBackInit_()` allocates `inflate_state` and binds a caller-owned window buffer.
- `inflateBack()` is the full decompression engine using `in_func` and `out_func` callbacks.
- `inflateBackEnd()` releases the allocated internal state.
- `fixedtables()` selects prebuilt or lazily built fixed Huffman tables.
- The implementation reuses `struct inflate_state`, `code`, and `inflate_fast()` from the ordinary inflate subsystem.

## Control Flow
`inflateBack()` resets state to `TYPE`, then runs a block-oriented state machine over stored, fixed, and dynamic deflate blocks. Macros such as `PULL`, `NEEDBITS`, and `ROOM` abstract callback input replenishment, bit-buffer maintenance, and flushing the output window through `out()`. Dynamic blocks build temporary decoding tables with `inflate_table()`, and the fast path delegates to `inflate_fast()` when enough input and output are available. On exit it flushes remaining output, returns unused input through `strm`, and reports `Z_STREAM_END`, `Z_DATA_ERROR`, `Z_BUF_ERROR`, or allocation/setup errors.

## Dependencies
- Internal zlib headers `zutil.h`, `inftrees.h`, `inflate.h`, and `inffast.h`.
- Callback type definitions and allocator hooks from `zlib.h` via those headers.
- Optionally `inffixed.h` when `BUILDFIXED` is not used.

## Integration Points
This API is an alternative front-end to the same inflate core concepts used by `inflate.c`. Programs like `gzip` or `unzip` can integrate it when they prefer callback-driven streaming and want to avoid copying from a secondary window buffer.

## Risks
- The callback contract is strict: if `in()` or `out()` misbehave, failures surface as `Z_BUF_ERROR`, which can hide the true application-layer cause.
- `BUILDFIXED` trades binary size for runtime table generation and is explicitly noted as not thread-safe during first-use initialization.
- The file duplicates much of `inflate.c`, so behavioral fixes must often be mirrored manually.

## Test/Build Signals
- The source comment explicitly says applications typically link either `infback.o` or `inflate.o`, not both.
- Successful builds require the same internal decode-table and fast-path infrastructure as standard inflate.
