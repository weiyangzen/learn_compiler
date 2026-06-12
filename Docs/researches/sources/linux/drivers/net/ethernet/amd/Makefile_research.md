# Research: sources/linux/drivers/net/ethernet/amd/Makefile

## Purpose
`Makefile` maps AMD Ethernet Kconfig symbols to kernel objects and subdirectories. It is the build glue for the AMD network driver subtree.

## Important APIs/data structures
Each `obj-$(CONFIG_...) += ...` line conditionally includes one object or directory in the kernel build. The file maps legacy and modern drivers including `a2065.o`, `amd8111e.o`, `ariadne.o`, `atarilance.o`, `declance.o`, `hplance.o`, `mvme147.o`, `pcnet32.o`, `sun3lance.o`, `sunlance.o`, `xgbe/`, and `pds_core/`.

The shared `7990.o` object is included alongside `hplance.o` for `CONFIG_HPLANCE` and alongside `mvme147.o` for `CONFIG_MVME147_NET`.

## Control flow
The file is declarative build logic. Kbuild evaluates each `obj-*` assignment using the resolved Kconfig symbol value and either omits, builds into vmlinux, or builds as a module according to that value.

## Dependencies
This Makefile depends on Kconfig symbols defined in the same directory's `Kconfig`. It also depends on corresponding source files and subdirectory Makefiles existing for each object or directory.

## Integration points
The `7990.c` generic LANCE routines are integrated here by being linked with platform-specific HPLANCE and MVME147 drivers. `AMD_XGBE` and `PDS_CORE` delegate builds into their subdirectories. The Makefile is included by the broader kernel networking build system when the AMD Ethernet directory is visited.

## Risks
Listing `7990.o` under multiple config lines means builds that enable both `HPLANCE` and `MVME147_NET` need Kbuild to handle duplicate object references correctly in the directory object list. Missing an object entry for a Kconfig option causes the option to be selectable but not built. Adding an object without matching dependencies can break architecture builds.

## Test/build signals
Build signals include successful `make M=drivers/net/ethernet/amd` style subtree builds for enabled configurations, and confirmation that `CONFIG_HPLANCE` and `CONFIG_MVME147_NET` link the shared `7990.o` routines with their platform driver objects.
