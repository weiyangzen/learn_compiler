# Research: sources/linux/arch/x86/boot/compressed/mkpiggy.c

## Purpose
Host-side build helper that converts the compressed kernel blob into assembly symbols the decompressor can link against. It does not run at boot; it prepares `input_data`, compressed length, and uncompressed length for the compressed image.

## Important APIs/Data Structures
- `main` reads the compressed file, seeks to the trailing 4-byte uncompressed-size footer, and emits assembly on stdout.
- `get_unaligned_le32` interprets the trailer as little-endian output length.
- Generated symbols include `input_data`, `input_data_end`, `input_len`, `output_len`, and `z_input_len`/`z_output_len`.

## Control Flow
The tool validates its argument list, opens the compressed file, seeks to the final four bytes, reads the stored original size, then uses `ftell` to derive the compressed size. It prints a small assembly fragment that `.incbin`s the file into `.rodata..compressed` and publishes matching size symbols in both compressed and generic `.rodata` sections.

## Dependencies
Depends only on libc facilities plus `tools/le_byteshift.h` for little-endian extraction. The emitted assembly is later consumed by the compressed boot build.

## Integration Points
Feeds `misc.c`, which references `input_data`, `input_len`, and `output_len` during decompression. The output format must stay in sync with the linker script and with the expectations noted in `header.S`.

## Risks
The tool assumes the final four bytes of the compressed stream contain the original size in the expected format; if the compression pipeline changes, the generated metadata becomes wrong. It also emits assembly text directly, so quoting or path handling bugs would break the build rather than fail at runtime.

## Test/Build Signals
Build signal is successful execution during the compressed-kernel build and a valid generated assembly wrapper. Runtime signal is indirect: the boot stub must decompress to the expected output length without overrunning its buffers.
