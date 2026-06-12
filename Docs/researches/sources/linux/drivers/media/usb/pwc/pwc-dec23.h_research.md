# Research: sources/linux/drivers/media/usb/pwc/pwc-dec23.h

## Purpose
This header defines the private state and public functions for PWC codec2/codec3 decompression.

## Important APIs/data structures
`struct pwc_dec23_private` contains a mutex, cached command fields, bit depth/scaling state, bitstream reservoir state, temporary color blocks, generated pass tables, subblock tables, bit-power masks, and DC/base color tables. It declares `pwc_dec23_init()` and `pwc_dec23_decompress()`.

## Control flow
There is no local executable flow. The structure is initialized by `pwc_dec23_init()` before compressed frames are decoded by `pwc_dec23_decompress()`.

## Dependencies
It forward-declares `struct pwc_device` and uses `struct mutex`, which is expected to be visible through included headers in consumers.

## Integration points
`pwc.h` embeds decoder state, `pwc-ctrl.c` calls the initializer during mode setup, and `pwc-uncompress.c` calls the decompressor when converting captured frames.

## Risks
The structure layout is large and tightly coupled to the table-generation algorithm in `pwc-dec23.c`. Missing mutex type visibility or mismatched table dimensions would break compilation.

## Test/build signals
Compile-time validation comes from successful embedding and use of the private state. Runtime validation is decompression correctness and thread-safe use through the state mutex.
