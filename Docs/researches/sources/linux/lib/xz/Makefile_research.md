# Research: sources/linux/lib/xz/Makefile

## Purpose
`xz/Makefile` wires the XZ decoder sources into the kernel build according to Kconfig selections.

## Important APIs and Data Structures
- `obj-$(CONFIG_XZ_DEC) += xz_dec.o` builds the main decompressor object.
- `xz_dec-y := xz_dec_syms.o xz_dec_stream.o xz_dec_lzma2.o` defines the base composite object.
- `xz_dec-$(CONFIG_XZ_DEC_BCJ) += xz_dec_bcj.o` conditionally adds BCJ filter support.
- `obj-$(CONFIG_XZ_DEC_TEST) += xz_dec_test.o` conditionally builds the tester module/object.

## Control Flow
When `CONFIG_XZ_DEC` is enabled, kbuild links `xz_dec.o` from the symbol-export, stream-container, and LZMA2 decoder objects. If `CONFIG_XZ_DEC_BCJ` is enabled, `xz_dec_bcj.o` is included in the same composite object. If `CONFIG_XZ_DEC_TEST` is enabled, the test driver is compiled separately.

## Dependencies
This Makefile depends on kbuild composite-object conventions and Kconfig symbols from `xz/Kconfig`.

## Integration Points
The object list must match symbols declared in `xz_private.h` and exported in `xz_dec_syms.c`. `xz_dec_stream.c` calls into `xz_dec_bcj.c` only when BCJ support is compiled, while `xz_dec_lzma2.c` supplies both XZ LZMA2 and optional MicroLZMA internals.

## Risks
- Omitting `xz_dec_bcj.o` while enabling BCJ macros would cause unresolved references or unsupported filter behavior.
- Adding new decoder source files requires updating the composite object list.
- Tester build is separate from the decoder object and depends on the exported public XZ API being available.

## Test/Build Signals
- Build should verify `xz_dec.o` links with and without `CONFIG_XZ_DEC_BCJ`.
- Module builds should verify exported symbols are available to `xz_dec_test.o` when `CONFIG_XZ_DEC_TEST=m`.
