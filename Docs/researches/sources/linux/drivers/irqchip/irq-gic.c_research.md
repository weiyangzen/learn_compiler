# Research: sources/linux/drivers/irqchip/irq-gic.c

## Purpose
This file implements the ARM GICv1/v2 interrupt controller, including distributor and CPU-interface initialization, SGI/PPI/SPI mapping, split EOI/deactivate support, suspend/resume save-restore, SMP IPI support, cascading GIC support, OF/ACPI probe, and optional KVM/VGIC metadata.

## Important APIs/Data Structures
`struct gic_chip_data` stores distributor/CPU interface bases, optional non-banked per-CPU bases, saved PM state, irqdomain, and IRQ count. `gic_chip` and `gic_chip_mode1` implement normal and split EOI/deactivate irqchip operations. `gic_irq_domain_hierarchy_ops` translates OF and fwnode interrupt specs and allocates Linux IRQs.

## Control Flow
OF/ACPI setup maps distributor and CPU-interface registers, detects quirks, selects split EOI/deactivate mode when possible, creates a linear irqdomain, initializes distributor targets/configuration, initializes the boot CPU interface, and registers the top-level handler. The handler reads `GIC_CPU_INTACK`, handles SGI source encoding, writes EOI in split mode, and dispatches through the domain. SMP setup allocates SGIs and registers CPU hotplug startup to initialize secondary CPU interfaces.

## Dependencies
The file depends on ARM GIC common helpers, ARM exception/CPU feature APIs, CPU PM notifiers, irqdomain, OF/ACPI MADT parsing, optional non-banked GIC support, optional GICv2m MSI support, and optional KVM VGIC information export.

## Integration Points
Numerous `IRQCHIP_DECLARE()` entries bind common ARM and Qualcomm-compatible GIC nodes. `gic_of_init_child()` supports secondary/cascaded GICs owned by another device. ACPI setup installs `ACPI_IRQ_MODEL_GIC` and a GSI-domain lookup. KVM integration populates `gic_v2_kvm_info` when VGIC resources and maintenance IRQs are available.

## Risks
EOI/deactivate mode depends on CPU interface size, hyp availability, and GICv2 detection; incorrect selection can break forwarded interrupts. Affinity programming depends on detected CPU interface masks and may require read-modify-write byte workarounds. PM save/restore must preserve distributor and PPI state across CPU or cluster power transitions. Broken firmware ranges and non-banked offsets are handled but remain fragile.

## Test/Build Signals
Build coverage comes from ARM GIC, SMP, CPU_PM, ACPI, KVM, and GICv2m configurations. Runtime signals include `GIC: Using split EOI/Deactivate mode` when applicable, successful SGI/IPI allocation, valid interrupt handling for SGI/PPI/SPI, working suspend/resume, and no warnings about missing CPU masks or malformed GIC resources.
