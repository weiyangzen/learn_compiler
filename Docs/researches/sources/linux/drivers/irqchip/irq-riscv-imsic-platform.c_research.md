# Research: sources/linux/drivers/irqchip/irq-riscv-imsic-platform.c

## Purpose
This file registers the IMSIC as a parent MSI irq domain for platform and PCI devices and implements the irq chip callbacks for allocated IMSIC vectors.

## Important APIs/data structures
- `imsic_irq_base_chip` defines mask, unmask, retrigger, ack, MSI compose, affinity, and move-cleanup callbacks.
- `imsic_irq_domain_alloc()` allocates one IMSIC vector and binds it to a Linux IRQ.
- `imsic_irq_set_affinity()` moves MSI delivery to a vector on another CPU, including a temporary-vector sequence for non-atomic MSI update paths.
- `imsic_msi_parent_ops` advertises supported MSI bus types and default MSI flags.

## Control flow
The platform probe verifies the fwnode established by early IMSIC setup and calls `imsic_irqdomain_init()`. Domain init creates a parent MSI irq domain with IMSIC state as host data and logs global geometry. Allocation rejects multi-MSI, allocates a vector from the IMSIC matrix, installs the chip with `handle_edge_irq`, and sets effective affinity. Free releases the vector. Compose-message callbacks turn vector CPU/local ID into an MSI address and data payload.

## Dependencies
The file depends on the IMSIC state allocator, Linux MSI parent-domain APIs, IRQ MSI library helpers, PCI/platform MSI domain selection, RISC-V IMSIC global config, and SMP affinity support.

## Integration points
The built-in platform driver matches `riscv,imsics`. ACPI setup can call `imsic_platform_acpi_probe()` early because PCI enumeration needs MSI domains before device enumeration. APLIC MSI mode and RPMI system MSI both rely on this IMSIC MSI domain.

## Risks
Multi-MSI allocation is explicitly unsupported. Affinity moves can fail with `-EBUSY` while a prior move is in flight, and non-atomic updates rely on later local synchronization to avoid lost interrupts. Device MSI domain setup must happen after early IMSIC state exists, otherwise probe returns `-ENODEV`.

## Test/build signals
Runtime signals include IMSIC global geometry logs, successful parent MSI domain creation, single-vector MSI allocation for platform and PCI devices, working MSI retrigger by MMIO write, debugfs vector summaries when enabled, and correct interrupt migration under CPU affinity changes.
