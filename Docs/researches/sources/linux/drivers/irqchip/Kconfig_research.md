# Research: sources/linux/drivers/irqchip/Kconfig

## Purpose
This Kconfig file defines the IRQ chip support menu and the configuration symbols for many interrupt-controller drivers, including the drivers listed in this work item.

## Important APIs/data structures
The root symbol is `IRQCHIP`, enabled when `OF_IRQ` or `ACPI_GENERIC_GSI` is available. Relevant symbols in this subset include `ARMADA_370_XP_IRQ`, `ALPINE_MSI`, `AL_FIC`, `EXYNOS_IRQ_COMBINER`, `ACLINT_SSWI`, `THEAD_C900_ACLINT_SSWI`, and `APPLE_AIC`, plus architecture-selected Aspeed and ATH79 drivers represented through architecture symbols in the Makefile.

## Control flow
Kconfig exposes or selects IRQ controller symbols according to architecture, firmware, PCI, MSI, SMP, and interrupt-domain capabilities. Many symbols are `bool` and selected by SoC platforms rather than directly presented. MSI-capable controllers select `GENERIC_MSI_IRQ`, `IRQ_MSI_LIB`, `PCI_MSI`, or hierarchy support as needed.

## Dependencies
Dependencies include OF/ACPI interrupt discovery, generic IRQ domains, generic IRQ chips, MSI infrastructure, PCI, architecture symbols, PM, SMP affinity support, and SoC-specific platform symbols.

## Integration points
The symbols feed `drivers/irqchip/Makefile`, controlling which IRQ controller implementation objects are built. They also establish cross-subsystem requirements for MSI, GIC, RISC-V ACLINT, Apple AIC, LoongArch, and other platform interrupt controllers.

## Risks
IRQ chip configuration is foundational: missing selects for IRQ domain or MSI helpers can cause build failures or runtime interrupt bring-up failures. Hidden `bool` options make architecture Kconfig integration critical. Cross-architecture compile-test coverage depends on each symbol's dependencies being precise.

## Test/build signals
Configuration checks should verify that enabling target SoC symbols pulls in required IRQ-domain/MSI helpers and corresponding objects. Runtime signals include early IRQCHIP_DECLARE probes, interrupt domain creation, and successful platform interrupt delivery.
