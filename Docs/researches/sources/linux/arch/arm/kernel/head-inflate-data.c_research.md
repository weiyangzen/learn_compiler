# Research: sources/linux/arch/arm/kernel/head-inflate-data.c

## Purpose
Decompresses an XIP kernel’s compressed `.data` segment very early in boot before global variables and allocators are usable.

## Important APIs/Data Structures
Exports `__inflate_kernel_data()`. Uses stack-allocated `z_stream_s`, `inflate_state`, linker-provided symbols `__data_loc`, `_edata_loc`, `_sdata`, and zlib inflate internals through `WS(strm)`.

## Control Flow
The function validates the gzip header, skips the fixed header bytes, initializes a zlib stream whose workspace lives entirely on the stack, inflates from ROM-backed compressed input into `_sdata`, and returns the remaining output space or `-1` on invalid input.

## Dependencies
Depends on `head.h` linker symbols and directly on zlib internal headers from `lib/zlib_inflate`, not only public wrappers.

## Integration Points
Used during XIP boot before normal kernel services are available. It assumes the linker reserved enough `.bss` scratch space for its stack-heavy execution.

## Risks
Because it runs before global state is initialized, any unexpected memory access pattern is fatal. The implementation assumes a simple gzip header shape and no dynamic allocation fallback.

## Test/Build Signals
Successful early boot of XIP kernels with compressed `.data` is the practical signal. A nonzero return indicates decompression or header validation failure.
