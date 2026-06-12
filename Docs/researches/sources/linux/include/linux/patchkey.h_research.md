# Research: sources/linux/include/linux/patchkey.h

## Purpose
Defines the `_PATCHKEY(id)` macro for sound patch key compatibility, with byte-order-specific encoding.

## Important APIs/Data Structures
The header includes UAPI patchkey definitions and maps `_PATCHKEY(id)` differently for big-endian and little-endian builds. Big-endian encodes as `0xfd00 | id`; little-endian encodes as `(id << 8) | 0x00fd`.

## Control Flow
There is no runtime flow. Preprocessor conditionals choose the encoding based on `__BIG_ENDIAN` or `__LITTLE_ENDIAN`, otherwise stop the build with an error.

## Dependencies
Includes `asm/byteorder.h` and `uapi/linux/patchkey.h`.

## Integration Points
Kernel sound headers include this for compatibility with legacy OSS-style patch key definitions. The file explicitly instructs users not to include it directly.

## Risks
The macro is ABI compatibility sensitive. Incorrect endian detection or duplicate `_PATCHKEY` definitions can break userspace-visible sound data formats.

## Test/Build Signals
Build signals are endian-specific compilation and absence of duplicate macro conflicts. Runtime impact is indirect through sound patch data compatibility.
