# Research: sources/linux/lib/zlib_dfltcc/Makefile

## Purpose
This Makefile builds the s390 DFLTCC acceleration object for zlib when `CONFIG_ZLIB_DFLTCC` is enabled.

## Important APIs/Data Structures
- `obj-$(CONFIG_ZLIB_DFLTCC) += zlib_dfltcc.o` gates the composite object on the Kconfig symbol.
- `zlib_dfltcc-objs := dfltcc.o dfltcc_deflate.o dfltcc_inflate.o` defines the constituent translation units.

## Control Flow
Kbuild evaluates the config-gated object line, then links the three listed objects into `zlib_dfltcc.o` when enabled. There is no runtime logic in this file.

## Dependencies
The build depends on the DFLTCC source files in the same directory and on architecture support headers used by those files, especially s390 facility and setup interfaces.

## Integration Points
The resulting object supplies the hooks included by `zlib_deflate/deflate.c` and `zlib_inflate/inflate.c` under `CONFIG_ZLIB_DFLTCC`. It also exports DFLTCC helper symbols used for availability checks and reset paths.

## Risks
If this Makefile omits one of the support objects, macro hooks may compile but fail at link time. The object should remain architecture/config gated because the implementation uses s390-specific inline assembly.

## Test/Build Signals
The primary signal is a kernel build with `CONFIG_ZLIB_DFLTCC=y` or `m`. Link errors around `dfltcc_*` symbols indicate object-list drift.
