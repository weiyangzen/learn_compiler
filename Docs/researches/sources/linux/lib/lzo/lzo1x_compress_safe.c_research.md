# Research: sources/linux/lib/lzo/lzo1x_compress_safe.c

## Purpose

This file builds the bounded-output variants of the LZO1X compressor by redefining safety macros and including `lzo1x_compress.c`. It avoids duplicating the compressor implementation while changing symbol names and output-capacity checks.

## Important APIs and Data Structures

- Macro-generated exported APIs: `lzo1x_1_compress_safe` and `lzorle1x_1_compress_safe`.
- `LZO_SAFE(name) name##_safe` renames every `LZO_SAFE()`-wrapped function in the included compressor body.
- `HAVE_OP(x) ((size_t)(op_end - op) >= (size_t)(x))` changes the compressor's `NEED_OP()` checks from no-ops into output-space checks.
- The underlying work memory, dictionary, bitstream version handling, and match encoding are inherited unchanged from `lzo1x_compress.c`.

## Control Flow

This file has no independent runtime flow beyond preprocessing. During compilation, it defines the safe macros and includes the full compressor source. Calls to the generated safe APIs execute the same generic and inner compression loops as the normal compressor, but every `NEED_OP()` branch can now return `LZO_E_OUTPUT_OVERRUN` if `*out_len` does not leave enough room.

## Dependencies

The file depends directly on `lzo1x_compress.c`, which in turn includes kernel module, kernel, unaligned, LZO API, and `lzodefs.h` headers. It depends on the included file using `LZO_SAFE()` and `HAVE_OP()` consistently around all output writes.

## Integration Points

The Makefile links `lzo1x_compress_safe.o` into the same `lzo_compress` composite object as the normal compressor. The generated safe symbols complement the normal `lzo1x_1_compress` and `lzorle1x_1_compress` APIs for callers that need compression to fail cleanly instead of requiring a pre-sized worst-case output buffer.

## Risks

This include-based pattern means edits to `lzo1x_compress.c` affect both normal and safe builds. Any new output write in the shared source must be guarded by `NEED_OP()` or otherwise proven within capacity, or the safe variant loses its main property. Since this file relies entirely on macro substitution, mismatched macro names or local variables such as `op_end` would become compile-time failures or silent safety gaps.

## Test and Build Signals

Build signals are successful compilation of `lzo1x_compress_safe.o` and exported `_safe` compressor symbols. Runtime tests should pass deliberately undersized output buffers and expect `LZO_E_OUTPUT_OVERRUN`, then verify successful round trips with sufficiently sized buffers for both classic LZO and LZO-RLE modes.
