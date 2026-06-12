# Research: sources/linux/lib/zstd/zstd_common_module.c

## Purpose

`zstd_common_module.c` exports Zstd common symbols shared by the compressor and decompressor modules. It packages FSE/Huffman metadata readers and Zstd error helpers as a small common kernel module.

## Important APIs and Data Structures

- Exported symbols: `FSE_readNCount`, `HUF_readStats`, `HUF_readStats_wksp`, `ZSTD_isError`, `ZSTD_getErrorName`, and `ZSTD_getErrorCode`.
- The file undefines the macro form of `ZSTD_isError` from `zstd_internal.h` before exporting the function symbol.
- Module metadata declares dual BSD/GPL licensing and description `Zstd Common`.

## Control Flow

There is no runtime control flow beyond module loading. The file registers exported symbols at build/link time so other kernel objects can resolve shared common Zstd routines.

## Dependencies

It includes `<linux/module.h>` plus Zstd common headers for Huffman, FSE, and internal error definitions. The exported functions are implemented in the common Zstd sources linked with this module.

## Integration Points

`zstd_compress` and `zstd_decompress` consumers depend on these common helpers for entropy table parsing and error handling. Kernel modules using Zstd wrappers can also rely on the exported error helpers.

## Risks

Exporting the wrong macro/function variant would break external linkage. Symbol visibility must align with how compressor and decompressor objects are split; missing exports produce unresolved symbols, while changing export licensing can affect module users.

## Test and Build Signals

Build signals include successful linking of Zstd compressor/decompressor modules against these exports and `modpost` visibility checks. Runtime signals are successful module load and correct `ZSTD_isError()`/error-name behavior for wrapper APIs.
