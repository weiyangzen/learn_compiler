# Research: sources/linux/drivers/pci/msi/legacy.c

## Purpose

This file provides the legacy architecture-specific PCI MSI setup and teardown path used when generic hierarchical MSI domains are not used. It supplies weak architecture hooks and adapts their return conventions to the PCI MSI core.

## Important APIs/Data Structures

- `arch_setup_msi_irq()`, `arch_teardown_msi_irq()`, `arch_setup_msi_irqs()`, and `arch_teardown_msi_irqs()` are weak hooks that architectures may override.
- `pci_msi_legacy_setup_msi_irqs()` invokes the architecture setup path and creates MSI sysfs state on success.
- `pci_msi_legacy_teardown_msi_irqs()` removes MSI sysfs state and tears down allocated architecture IRQs.
- `pci_msi_setup_check_result()` handles partial MSI-X success by counting associated descriptors.

## Control Flow

The weak `arch_setup_msi_irqs()` implementation rejects multi-vector MSI because only architecture overrides can safely support it. Otherwise, it walks not-associated MSI descriptors and calls `arch_setup_msi_irq()` for each. Teardown walks associated descriptors and calls `arch_teardown_msi_irq()` for each vector in each descriptor.

`pci_msi_legacy_setup_msi_irqs()` runs the arch setup, normalizes negative MSI-X failures into a positive "available vector count" when some descriptors were allocated, and creates MSI device sysfs files only on full success. Teardown destroys those sysfs files before invoking architecture teardown.

## Dependencies

The file depends on MSI descriptor iteration from the generic MSI core, PCI capability IDs, and declarations from `msi.h`. Architecture overrides provide real IRQ programming on platforms that use this fallback.

## Integration Points

`irqdomain.c` calls these functions when no hierarchical MSI domain is attached. `msi.c` relies on this path to allocate vectors, expose sysfs state, and free descriptors for older platform support.

## Risks

Return values are intentionally mixed: negative errno, zero success, and positive "try fewer vectors" values. Misinterpreting those values can break retry logic in the common MSI enable path. Partial MSI-X allocation must be reported correctly or callers may either leak descriptors or incorrectly fail devices that could run with fewer vectors.

## Test/Build Signals

- Build signal: enabled when `CONFIG_PCI_MSI_ARCH_FALLBACKS` is active.
- Runtime signal: MSI enable succeeds on platforms without hierarchical MSI domains.
- Retry signal: MSI-X requests larger than available resources should return a smaller positive vector count.
- Teardown signal: sysfs MSI entries disappear and arch IRQ teardown runs for every associated vector.
