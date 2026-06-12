# Research: sources/linux/drivers/media/platform/renesas/rzg2l-cru/Makefile

## Purpose

This Makefile wires the RZ/G2L CRU directory into the kernel build by mapping Kconfig symbols to the CSI-2 receiver object and the multi-file CRU driver object.

## Important APIs/Data Structures

- `obj-$(CONFIG_VIDEO_RZG2L_CSI2) += rzg2l-csi2.o` builds the CSI-2 receiver as its own object or module.
- `rzg2l-cru-objs = rzg2l-core.o rzg2l-ip.o rzg2l-video.o` defines the component objects linked into `rzg2l-cru.o`.
- `obj-$(CONFIG_VIDEO_RZG2L_CRU) += rzg2l-cru.o` connects the composite CRU object to the Kconfig symbol.

## Control Flow

There is no runtime flow. Kbuild evaluates the `obj-*` variables after configuration. If CSI-2 is enabled, it compiles `rzg2l-csi2.c`. If CRU is enabled, it compiles and links `rzg2l-core.c`, `rzg2l-ip.c`, and `rzg2l-video.c` into the single `rzg2l-cru` module or built-in object.

## Dependencies

The file depends on the Kbuild object naming convention and on symbols declared in the adjacent Kconfig. The composite object depends on cross-file symbols declared in `rzg2l-cru.h`.

## Integration Points

This is the build integration point between configuration and source layout. It preserves a clean module split: CSI-2 receiver support can be built independently from the CRU capture engine, while CRU internals are linked as one driver.

## Risks

Adding a new C file without updating `rzg2l-cru-objs` would cause unresolved references or dead code. Renaming object files without matching module names would break module help text and expected artifact names.

## Test/Build Signals

Build signals are generated objects `rzg2l-csi2.o`, `rzg2l-core.o`, `rzg2l-ip.o`, `rzg2l-video.o`, and linked `rzg2l-cru.o` when the corresponding configs are enabled. Module builds should produce `rzg2l-csi2.ko` and `rzg2l-cru.ko`.
