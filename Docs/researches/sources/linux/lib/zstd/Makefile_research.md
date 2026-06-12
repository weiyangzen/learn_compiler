# Research: sources/linux/lib/zstd/Makefile

## Purpose
This Makefile defines the kernel Zstd compression, decompression, and common composite objects and maps each Kconfig option to its object list.

## Important APIs/Data Structures
- `obj-$(CONFIG_ZSTD_COMPRESS) += zstd_compress.o`
- `obj-$(CONFIG_ZSTD_DECOMPRESS) += zstd_decompress.o`
- `obj-$(CONFIG_ZSTD_COMMON) += zstd_common.o`
- `zstd_compress-y`, `zstd_decompress-y`, and `zstd_common-y` list module wrapper and library implementation objects.

## Control Flow
Kbuild evaluates the config gates and links the listed object files into the relevant composite targets. There is no runtime control flow.

## Dependencies
The object lists reference files under `compress/`, `decompress/`, and `common/`, including the listed common files `debug.o`, `entropy_common.o`, and `error_private.o`.

## Integration Points
This file is the build integration point that makes the in-kernel Zstd library available according to configured compression/decompression needs. `zstd_common.o` supplies shared entropy, error, FSE, and common helpers needed by both compressor and decompressor paths.

## Risks
Object-list drift can produce link failures or missing functionality. Compression and decompression depend on common objects, so Kconfig combinations must ensure `CONFIG_ZSTD_COMMON` is selected where required.

## Test/Build Signals
Build kernels with `CONFIG_ZSTD_COMPRESS`, `CONFIG_ZSTD_DECOMPRESS`, and `CONFIG_ZSTD_COMMON` combinations. Link errors around FSE/HUF/error/debug symbols indicate Makefile or Kconfig dependency problems.
