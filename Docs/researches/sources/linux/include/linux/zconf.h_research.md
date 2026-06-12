# Research: sources/linux/include/linux/zconf.h

## Purpose
This header supplies the kernel zlib configuration constants and basic zlib scalar typedefs. It centralizes default memory/window parameters used by deflate and inflate declarations in `linux/zlib.h`.

## Important APIs/Data Structures
`MAX_MEM_LEVEL` defaults to 8 and bounds the deflate memory level. `MAX_WBITS` defaults to 15, giving a 32 KiB LZ77 window for deflate and the maximum inflate window. `DEF_WBITS` defaults to `MAX_WBITS` for decompression, and `DEF_MEM_LEVEL` is 8 unless `MAX_MEM_LEVEL` is smaller. Type aliases define `Byte` as `unsigned char`, `uInt` as `unsigned int`, `uLong` as `unsigned long`, and `voidp` as `void *`.

## Control Flow
There is no runtime control flow in this header. The preprocessor assigns defaults only when the build has not already defined the parameter macros, allowing a compilation unit or build system to reduce zlib memory use by lowering `MAX_WBITS` and `MAX_MEM_LEVEL` before inclusion.

## Dependencies
This header has no include dependencies of its own. It is consumed by `linux/zlib.h` and by any zlib implementation code that expects the zlib-style scalar aliases and memory parameter macros.

## Integration Points
Kernel compression and decompression code includes this file indirectly through `linux/zlib.h`. The configuration values feed workspace sizing, `zlib_deflateInit()` defaults, `zlib_inflateInit()` defaults, and the valid range of explicit `deflateInit2` or `inflateInit2` parameters.

## Risks
Reducing `MAX_WBITS` can make minigzip-style tools unable to extract normal gzip files created with larger windows, as noted in the header. Lower memory settings reduce compression ratio or compatibility. The typedef names mirror upstream zlib conventions and can collide if mixed with other zlib headers in an unusual include environment. `uLong` is only specified as 32 bits or more, so ABI assumptions should use fixed-width types when persistent formats are involved.

## Test/Build Signals
Build signals include default compilation and builds overriding `MAX_WBITS` or `MAX_MEM_LEVEL`. Runtime signals appear through `linux/zlib.h` users: workspace sizes should match the configured limits, deflate/inflate initialization should reject out-of-range parameters, and gzip/zlib compatibility tests should cover any nondefault window-size configuration.
