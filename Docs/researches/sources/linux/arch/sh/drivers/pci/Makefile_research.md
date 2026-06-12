# Research: sources/linux/arch/sh/drivers/pci/Makefile

## Purpose
Build-script fragment for `sources/linux/arch/sh/drivers/pci/Makefile` that selects which SuperH board or boot objects are compiled, and therefore controls which low-level support files enter the final image.

## Important APIs/Data Structures
- Build variables: `obj-y`, `obj-$(CONFIG_CPU_SUBTYPE_SH7751)`, `obj-$(CONFIG_CPU_SUBTYPE_SH7751R)`, `obj-$(CONFIG_CPU_SUBTYPE_SH7763)`, `obj-$(CONFIG_CPU_SUBTYPE_SH7780)`, `obj-$(CONFIG_CPU_SUBTYPE_SH7785)`, `obj-$(CONFIG_CPU_SUBTYPE_SH7786)`, `obj-$(CONFIG_SH_DREAMCAST)`, ....
- Referenced build targets or objects: `common.o`, `pci.o`, `pci-sh7751.o`, `ops-sh4.o`, `pci-sh7780.o`, `pcie-sh7786.o`, `ops-sh7786.o`, `ops-dreamcast.o`, ....
- Configuration gates: `CONFIG_CPU_SUBTYPE_SH7751`, `CONFIG_CPU_SUBTYPE_SH7751R`, `CONFIG_CPU_SUBTYPE_SH7763`, `CONFIG_CPU_SUBTYPE_SH7780`, `CONFIG_CPU_SUBTYPE_SH7785`, `CONFIG_CPU_SUBTYPE_SH7786`, `CONFIG_SH_DREAMCAST`, `CONFIG_SH_SECUREEDGE5410`, ....

## Control Flow
There is no runtime control flow. Kbuild parses the variable assignments in order, merges them with configuration state, and then decides which source files or generated artifacts participate in the build.

## Dependencies
- Build-time file dependencies: `common.o`, `pci.o`, `pci-sh7751.o`, `ops-sh4.o`, `pci-sh7780.o`, `pcie-sh7786.o`, `ops-sh7786.o`, `ops-dreamcast.o`, ....
- Build-time config dependencies: `CONFIG_CPU_SUBTYPE_SH7751`, `CONFIG_CPU_SUBTYPE_SH7751R`, `CONFIG_CPU_SUBTYPE_SH7763`, `CONFIG_CPU_SUBTYPE_SH7780`, `CONFIG_CPU_SUBTYPE_SH7785`, `CONFIG_CPU_SUBTYPE_SH7786`, `CONFIG_SH_DREAMCAST`, `CONFIG_SH_SECUREEDGE5410`, ....

## Integration Points
- Forms part of the SH PCI stack: host-controller drivers, access ops, generic scan logic, and board fixups must match each other's expectations.
- Its main integration point is the build/config pipeline rather than runtime call sites.

## Risks
- A small declarative change can silently alter the build graph, leaving features unbuilt or enabling the wrong board/controller combination.
- Because these files gate low-level code, configuration drift often surfaces only as missing symbols or non-booting hardware images.

## Test/Build Signals
- Primary signal is successful Kbuild evaluation: the referenced objects should appear or disappear exactly as the selected `CONFIG_` symbols require.
- Regressions usually show up as missing-object link errors, unexpected images, or absent board support in the built kernel.
