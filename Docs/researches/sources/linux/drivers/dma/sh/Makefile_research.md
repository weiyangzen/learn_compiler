# Research: sources/linux/drivers/dma/sh/Makefile

## Purpose
This Makefile maps the SuperH/Renesas DMA Kconfig symbols to the actual object files that implement the helper layer and individual controller drivers in `drivers/dma/sh/`.

## Important APIs/Data Structures
- `obj-$(CONFIG_SH_DMAE_BASE) += shdma-base.o` builds the shared helper layer when enabled.
- `shdma-objs := shdmac.o` and `obj-$(CONFIG_SH_DMAE) += shdma.o` define the classic SuperH DMAC composite object.
- `obj-$(CONFIG_RCAR_DMAC) += rcar-dmac.o`, `obj-$(CONFIG_RENESAS_USB_DMAC) += usb-dmac.o`, and `obj-$(CONFIG_RZ_DMAC) += rz-dmac.o` wire the Renesas controller drivers to their symbols.

## Control Flow
- Kconfig selects one or more symbols, and this Makefile turns those selections into built-in or modular objects.
- `shdma.o` is produced as an aggregate object from `shdmac.o`, while the other controller drivers are one-object mappings.
- Disabling a symbol excludes its object entirely from the build.

## Dependencies
- Depends on the corresponding symbols defined in `drivers/dma/sh/Kconfig`.
- Indirectly depends on the source files named in the object rules and any common DMAengine infrastructure those sources include.

## Integration Points
- Provides the build-time mirror of the family split expressed in Kconfig: one helper object, one composite SuperH DMAC object, and separate Renesas controller objects.
- Ensures shared helper code can be built independently of the older controller implementation.

## Risks
- Composite object definitions like `shdma-objs := shdmac.o` can drift if source files are renamed or split without updating the Makefile.
- The file itself is simple, but stale Kconfig/object mapping would cause missing-driver or link-time failures.

## Test/Build Signals
- Build signal: `make` should compile only the objects whose `CONFIG_*` symbols are enabled, and `shdma.o` should be linked from `shdmac.o` when `CONFIG_SH_DMAE` is set.
- Packaging signal: module versus built-in behavior is inherited from the Kconfig symbol values.

