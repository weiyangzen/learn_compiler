# Research: sources/linux/drivers/mmc/host/Kconfig

## Purpose
`drivers/mmc/host/Kconfig` defines the configuration menu for MMC/SD/SDIO host controller drivers. It controls which host drivers and helper features can be built for a kernel configuration.

## Important APIs/data structures
The file is Kconfig data rather than C code. Important symbols include common helpers such as `MMC_DEBUG`, `MMC_SDHCI`, `MMC_SDHCI_PLTFM`, `MMC_SDHCI_UHS2`, `MMC_CQHCI`, `MMC_HSQ`, `MMC_TMIO_CORE`, and many platform/bus-specific host symbols such as `MMC_SDHCI_PCI`, `MMC_SDHCI_ACPI`, `MMC_MTK`, `MMC_DW`, `MMC_SPI`, `MMC_REALTEK_PCI`, and `MMC_SUNXI`.

## Control flow
Kconfig control flow is declarative. `depends on` constrains symbol visibility/selectability, `select` forces lower-level helpers, `imply` suggests optional dependencies, defaults enable expected platform choices, and help text guides users. The menu starts with a host-controller comment and then lists generic, SDHCI, platform, PCI, USB, SPI, DMA, and SoC-specific host options.

## Dependencies
Symbols depend on architecture selectors, bus frameworks (`PCI`, `USB`, `OF`, `ACPI`), DMA and clock/regulator frameworks, platform SoC symbols, and shared MMC helper symbols. Several drivers select common support such as `MMC_SDHCI_IO_ACCESSORS`, `MMC_CQHCI`, `MMC_HSQ`, `REGMAP_MMIO`, or platform glue.

## Integration points
The selected symbols drive `drivers/mmc/host/Makefile` object inclusion. They also shape compile coverage for host callbacks consumed by the core SD/SDIO files, including UHS-II, CQHCI, SDIO IRQ, GPIO, and platform-specific voltage/timing capabilities.

## Risks
Incorrect `depends on` can expose drivers on unsupported builds or hide valid compile-test coverage. Incorrect `select` can force dependencies without their own requirements, causing build failures. UHS-II and CQHCI helper symbols must line up with Makefile object rules and host driver expectations.

## Test/build signals
Signals include successful `oldconfig`/`menuconfig`, build coverage with representative allmodconfig and platform configs, expected module availability for selected host drivers, and absence of unresolved symbols from missing helper selections.
