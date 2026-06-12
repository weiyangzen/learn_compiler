# Research: sources/linux/drivers/media/test-drivers/Makefile

## Purpose

This Makefile maps test-driver Kconfig symbols to the subdirectories or objects built under `drivers/media/test-drivers`. It is the build-system counterpart to the top-level media test-driver Kconfig.

## Important APIs/Data Structures

- `obj-$(CONFIG_DVB_VIDTV) += vidtv/` descends into the virtual DVB driver directory.
- `obj-$(CONFIG_VIDEO_VICODEC) += vicodec/` descends into the virtual codec driver directory.
- `obj-$(CONFIG_VIDEO_VIM2M) += vim2m.o`, `obj-$(CONFIG_VIDEO_VIMC) += vimc/`, `obj-$(CONFIG_VIDEO_VIVID) += vivid/`, and `obj-$(CONFIG_VIDEO_VISL) += visl/` hook the remaining test drivers.
- The file documents that entries should stay alphabetically sorted by Kconfig name.

## Control Flow

- Kbuild expands each `obj-$(CONFIG_...)` assignment according to whether the symbol is disabled, built-in, or modular.
- Directory entries delegate object composition to each child Makefile.
- Direct object entries compile single-file drivers in this directory.

## Dependencies

- Consumes symbols from `drivers/media/test-drivers/Kconfig` and sourced child Kconfig files.
- Relies on Kbuild recursive directory handling for `vidtv/`, `vicodec/`, `vimc/`, `vivid/`, and `visl/`.

## Integration Points

- Integrated from the parent media driver Makefile when media test drivers are part of the selected kernel configuration.
- Child Makefiles for vicodec and vidtv define the exact object lists for those modules.

## Risks

- Kconfig/Makefile symbol mismatch would make a configured driver fail to build or silently not build.
- Sort-order drift is low risk functionally but makes future driver additions harder to review.
- Directory entries assume the child Makefiles are complete and correctly named.

## Test/Build Signals

- `CONFIG_VIDEO_VICODEC=m` should produce a `vicodec` module from the `vicodec/` directory.
- `CONFIG_DVB_VIDTV=m` should produce the vidtv bridge, tuner, and demod modules from the `vidtv/` directory.
- A kernel build with all test-driver symbols enabled is the primary validation for this file.
