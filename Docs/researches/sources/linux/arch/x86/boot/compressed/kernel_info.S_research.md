# Research: sources/linux/arch/x86/boot/compressed/kernel_info.S

## Purpose
This file emits a small read-only `kernel_info` data blob into the compressed kernel image, providing structured metadata about the kernel image format and supported setup-data type range.

## Important APIs/Data Structures
- Exported symbols: `kernel_info`, `kernel_info_var_len_data`, and `kernel_info_end`.
- The blob begins with the ASCII signature `"LToP"`, followed by structure size fields and `SETUP_TYPE_MAX`.

## Control Flow
- There is no runtime logic. The assembler emits a fixed header and currently an empty variable-length region.
- Consumers are expected to locate `kernel_info` by symbol and parse the encoded fields.

## Dependencies
- Depends on `<asm/bootparam.h>` for `SETUP_TYPE_MAX`.
- The symbol is part of the compressed image and is included in zoffset extraction rules in `boot/Makefile`.

## Integration Points
- The build system treats `kernel_info` as one of the key symbols whose offset may need to be exposed.
- Boot tooling or later kernel code can use the blob to understand setup-data compatibility limits.

## Risks
- The blob is a binary contract. Changing field order, sizes, or signature requires synchronized consumer updates.
- The variable-length area is currently empty, so future extension must preserve the size fields’ meaning.

## Test/Build Signals
- Build signal is successful assembly and presence of `kernel_info` in the compressed image symbol table.
- Consumer-side parsing of the signature and size fields is the runtime validation path.
