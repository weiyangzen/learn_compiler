# Research: sources/linux/drivers/mmc/host/Makefile

## Purpose
`drivers/mmc/host/Makefile` maps MMC host-controller Kconfig symbols to the object files built into the kernel or modules. It is the build-system counterpart to the host `Kconfig`.

## Important APIs/data structures
The file uses kbuild variables such as `obj-$(CONFIG_...)`, composite object lists like `armmmci-y`, `sdhci-pci-y`, `cqhci-y`, and `sdhci-xenon-driver-y`, and conditional CFLAGS for `CONFIG_CB710_DEBUG`. Key object mappings include SDHCI core/glue drivers, DesignWare variants, Renesas/TMIO drivers, Realtek readers, CQHCI/HSQ helpers, UHS-II SDHCI support, and many SoC-specific hosts.

## Control flow
Kbuild evaluates each `obj-$(CONFIG_SYMBOL)` assignment according to whether the symbol is built-in, modular, or disabled. Composite variables collect multiple objects into one module or built-in unit. The `ifeq ($(CONFIG_CB710_DEBUG),y)` block adds `-DDEBUG` for that driver only.

## Dependencies
The Makefile depends on symbols defined in `drivers/mmc/host/Kconfig` and related Kconfig files. It assumes source files matching each object name exist in the host directory and that selected helper objects satisfy symbols referenced by platform drivers.

## Integration points
This file determines which host drivers are available to the MMC core attach paths in `sd.c`, `sdio.c`, and `sd_uhs2.c`. For example, `CONFIG_MMC_SDHCI_UHS2` builds `sdhci-uhs2.o`, while `CONFIG_MMC_CQHCI` builds `cqhci.o` plus optional crypto support.

## Risks
Mismatched Kconfig symbols or object names cause missing driver builds or direct build failures. Composite modules must include all required pieces. Ordering is usually not semantic in kbuild, but duplicate or conflicting object assignments can still create confusing build products.

## Test/build signals
Signals include successful kernel builds for built-in and module configurations, expected `.ko` names for modular drivers, correct inclusion of composite object members, and no missing-object errors when host Kconfig symbols are enabled.
