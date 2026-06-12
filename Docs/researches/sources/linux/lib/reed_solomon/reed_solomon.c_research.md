# Research: sources/linux/lib/reed_solomon/reed_solomon.c

## Purpose
This file implements the generic runtime-configurable Reed-Solomon library. It manages codec construction and sharing, exposes initialization/free APIs, and wraps the generic encode/decode templates for 8-bit and 16-bit data widths.

## Important APIs/Data Structures
Core structures are `struct rs_codec`, which stores field tables and generator polynomial data, and `struct rs_control`, which points to a codec and owns per-instance decode buffers. Exported APIs include `init_rs_gfp()`, `init_rs_non_canonical()`, `free_rs()`, and config-dependent `encode_rs8()`, `decode_rs8()`, `encode_rs16()`, and `decode_rs16()`. `codec_list` and `rslistlock` share identical codec tables across controls.

## Control Flow
`codec_init()` allocates a codec, builds `alpha_to` and `index_of` Galois-field tables from either a primitive polynomial or generator function, verifies primitiveness, computes `iprim`, builds the generator polynomial, converts it to index form, and adds the codec to the global list. `init_rs_internal()` validates parameters, allocates a control plus decode buffers, reuses a matching codec if present, or creates a new one. `free_rs()` decrements the codec user count and frees codec tables when the last control is released. Wrapper functions include the encoder and decoder templates inside type-specific function bodies.

## Dependencies
The file depends on kernel allocation APIs, mutexes, lists, module infrastructure, `<linux/rslib.h>`, and config symbols controlling encoder/decoder variants. It also depends on `encode_rs.c` and `decode_rs.c` as include templates.

## Integration Points
Drivers and modules call `init_rs()`/`init_rs_gfp()` during setup, use encode/decode wrappers during operation, and call `free_rs()` at teardown. Hardware-assisted users can pass precomputed syndromes into the decoder wrappers.

## Risks
Codec initialization can be expensive and should not be done on time-critical paths. Decoding is not reentrant per `rs_control` because scratch buffers live in the control object. Parameter validation rejects impossible field/code settings, but invalid decode lengths can still hit template assertions. Codec sharing is protected by `rslistlock`; changes must preserve users accounting.

## Test/Build Signals
`test_rslib.c` is the local test module for RS encode/decode behavior. Build coverage depends on `CONFIG_REED_SOLOMON` and the individual encoder/decoder config symbols.

