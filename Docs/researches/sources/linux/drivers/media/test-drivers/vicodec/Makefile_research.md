# Research: sources/linux/drivers/media/test-drivers/vicodec/Makefile

## Purpose

This Makefile defines the object composition for the vicodec module and connects it to `CONFIG_VIDEO_VICODEC`.

## Important APIs/Data Structures

- `vicodec-objs := vicodec-core.o codec-fwht.o codec-v4l2-fwht.o` composes the module from the V4L2 device core, the raw FWHT codec, and the V4L2/FWHT adapter.
- `obj-$(CONFIG_VIDEO_VICODEC) += vicodec.o` tells Kbuild to build the composed module when the symbol is enabled.

## Control Flow

- Kbuild compiles each listed object, then links them into `vicodec.o`.
- The resulting object is built-in or modular according to the tristate value of `CONFIG_VIDEO_VICODEC`.

## Dependencies

- Consumes `CONFIG_VIDEO_VICODEC` from `vicodec/Kconfig`.
- The object list encodes the internal dependency that `vicodec-core.c` calls into `codec-v4l2-fwht.c`, which calls into `codec-fwht.c`.

## Integration Points

- The parent test-driver Makefile descends into this directory when `CONFIG_VIDEO_VICODEC` is enabled.
- Module init/exit live in `vicodec-core.c`; this Makefile ensures the helper codec objects are linked into the same module.

## Risks

- Omitting either codec helper object would produce unresolved symbols for encode/decode paths.
- Adding a new codec frontend or backend requires updating this object list or calls from `vicodec-core.c` will not link.

## Test/Build Signals

- A successful `CONFIG_VIDEO_VICODEC=m` build should link one `vicodec` module with all three objects.
- Linker errors around `v4l2_fwht_*` or `fwht_*` functions indicate object-list drift.
