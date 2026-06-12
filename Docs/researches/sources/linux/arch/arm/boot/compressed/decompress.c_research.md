# Research: sources/linux/arch/arm/boot/compressed/decompress.c

## Purpose
This file is the decompressor front end that selects and includes the correct generic decompression engine for the configured kernel compression format, normalizes a minimal libc-like environment, and exports a single `do_decompress()` entry point.

## Important APIs/data structures
- The file includes one of `decompress_inflate.c`, `decompress_unlzo.c`, `decompress_unlzma.c`, `decompress_unxz.c`, or `decompress_unlz4.c` based on config.
- `do_decompress(u8 *input, int len, u8 *output, void (*error)(char *x))` is the exported API.
- A small set of string function declarations and macro overrides exist to satisfy included decompressor code.

## Control flow
- Compile time selects exactly one decompressor implementation via preprocessor inclusion.
- `do_decompress()` is a thin wrapper around the included implementation's `__decompress()` entry point.

## Dependencies
- Depends on compression format config symbols and generic decompressor sources under `lib/`.
- Includes local `misc.h`, which provides the decompressor runtime environment.

## Integration points
- Called by the ARM decompressor runtime after it has loaded/computed the compressed payload boundaries.
- For XZ specifically, the file undefines `memmove` and `memcpy` to avoid KASAN helper substitution in this environment.

## Risks
- The decompressor environment is intentionally minimal; missing assumptions from included generic decompressors can break early boot.
- Because behavior is selected by preprocessor inclusion, config mistakes alter code shape substantially without local source changes.

## Test/build signals
- Build success requires the selected decompressor source to compile in the decompressor environment.
- Runtime success is simply correct decompression of `piggy_data` into the kernel image buffer.
