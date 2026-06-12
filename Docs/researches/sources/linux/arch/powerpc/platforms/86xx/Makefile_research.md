# Research: sources/linux/arch/powerpc/platforms/86xx/Makefile

## Purpose
This Kbuild makefile controls how the `sources/linux/arch/powerpc/platforms/86xx/Makefile` subtree is assembled into the PowerPC platform build. It maps configuration symbols to objects or subdirectories, so it is the build-time bridge between Kconfig choices and the board, SMP, interrupt, or helper code that actually links into the kernel; current entries include `obj-y				:= pic.o common.o`, `obj-$(CONFIG_SMP)		+= mpc86xx_smp.o`, `obj-$(CONFIG_GEF_SBC610)	+= gef_sbc610.o`, `obj-$(CONFIG_GEF_SBC310)	+= gef_sbc310.o`, `obj-$(CONFIG_GEF_PPC9A)		+= gef_ppc9a.o`, `obj-$(CONFIG_MVME7100)          += mvme7100.o`.

## Important APIs/Data Structures
The important build-side API is the set of Kbuild assignments `obj-y				:= pic.o common.o`, `obj-$(CONFIG_SMP)		+= mpc86xx_smp.o`, `obj-$(CONFIG_GEF_SBC610)	+= gef_sbc610.o`, `obj-$(CONFIG_GEF_SBC310)	+= gef_sbc310.o`, `obj-$(CONFIG_GEF_PPC9A)		+= gef_ppc9a.o`, `obj-$(CONFIG_MVME7100)          += mvme7100.o`. Those lines decide which objects or directories become part of the platform image for each configuration.

## Control Flow
Control flow is also declarative: when Kbuild evaluates this file, each `obj-*` assignment conditionally appends objects or directories based on the final `.config`, and those selections determine the linked platform code.

## Dependencies
Its effective dependencies are the controlling `CONFIG_*` symbols on each `obj-*` line, because those symbols decide whether the platform directory contributes anything to the link.

## Integration Points
Integration happens through Kbuild: this file is included by the parent makefile and contributes objects or directories that in turn register machine descriptors, drivers, or helper subsystems.

## Risks
Makefile mistakes manifest as missing objects, duplicate linkage, or features that appear configured but never build. Because this layer is purely build-time, problems tend to surface as link failures or missing runtime registration hooks.

## Test/Build Signals
Kbuild activation is visible through `obj-y				:= pic.o common.o`, `obj-$(CONFIG_SMP)		+= mpc86xx_smp.o`, `obj-$(CONFIG_GEF_SBC610)	+= gef_sbc610.o`, `obj-$(CONFIG_GEF_SBC310)	+= gef_sbc310.o`, `obj-$(CONFIG_GEF_PPC9A)		+= gef_ppc9a.o`, `obj-$(CONFIG_MVME7100)          += mvme7100.o`.
