# Research: sources/linux/drivers/clk/sunxi-ng/Makefile

## Purpose
This Makefile assembles the Allwinner `sunxi-ng` clock subsystem. It builds the shared `sunxi-ccu` support library and conditionally links SoC-specific CCU drivers based on the Kconfig symbols defined beside it.

## Important APIs/data structures
The important interface is Kbuild object composition:
- `obj-$(CONFIG_SUNXI_CCU) += sunxi-ccu.o` creates the common CCU library.
- `sunxi-ccu-y += ...` lists reusable framework pieces such as `ccu_common.o`, `ccu_reset.o`, and the factor-specific implementations (`ccu_div.o`, `ccu_nkmp.o`, `ccu_nm.o`, `ccu_mp.o`, etc.).
- Per-SoC lines like `obj-$(CONFIG_SUN20I_D1_CCU) += sun20i-d1-ccu.o` and `sun20i-d1-ccu-y += ccu-sun20i-d1.o` bind config symbols to the concrete driver translation unit.

## Control flow
This is declarative build control flow. Kbuild first resolves config symbols, then includes the common framework, then emits one composite object per enabled SoC. Multi-file products such as `sun9i-a80-ccu.o` also pull in related DE and USB CCU objects.

## Dependencies
Dependencies are externalized to Kconfig. Internally, the file depends on the shared CCU framework object names remaining stable and on each SoC driver source matching the Kbuild target names.

## Integration points
The Makefile is the integration seam between `Kconfig` and the driver sources. It also documents the reusable factoring of the CCU framework: base clock types, multi-factor clock types, reset support, and per-SoC glue.

## Risks
Name drift between config symbols, composite targets, and source filenames would silently drop support for a platform or cause link failures. Because many lines share the same pattern, copy/paste mistakes are plausible when new SoCs are added.

## Test/build signals
This file directly controls compilation and linkage. Successful per-SoC builds are the primary signal that the object graph is coherent; failures here would usually present as missing objects, unresolved symbols, or disabled drivers despite matching Kconfig selections.
