# Research: sources/linux/include/linux/irqchip/irq-msi-lib.h

## Purpose
This header declares shared helpers for irqchip-backed MSI domain selection and per-device MSI domain initialization.

## Important APIs and Data Structures
Macros `MATCH_PCI_MSI` and `MATCH_PLATFORM_MSI` provide bus-token match bits. APIs are `msi_lib_irq_domain_select()` and `msi_lib_init_dev_msi_info()`.

## Control Flow
MSI-capable irqchip domains use `msi_lib_irq_domain_select()` to match firmware specs against PCI or platform MSI bus tokens, then initialize `msi_domain_info` for a device through `msi_lib_init_dev_msi_info()`.

## Dependencies
The header depends on bit helpers, IRQ domains, and MSI infrastructure. `MATCH_PCI_MSI` compiles to zero when `CONFIG_PCI_MSI` is disabled.

## Integration Points
It integrates irqchip drivers with generic MSI domain setup for PCI and platform devices.

## Risks
Domain selection must use the right bus-token mask or MSI allocation can land in the wrong parent domain. PCI MSI support is feature-gated.

## Test/Build Signals
Builds should cover PCI MSI enabled and disabled. Runtime tests should verify MSI domain selection for PCI and platform MSI devices and correct per-device MSI info initialization.
