# Research: sources/linux/drivers/irqchip/irq-gic-v3.c

## Purpose

This file is the primary ARM GICv3/GICv4 interrupt controller driver. It maps and initializes the distributor and redistributors, configures the CPU interface, installs the interrupt handler, creates the root irqdomain for SGIs, PPIs, SPIs, extended PPIs/SPIs, and LPIs, and wires optional MSI/ITS, MBI, GICv2m, pseudo-NMI, SMP IPI, CPU hotplug, CPU PM, KVM, OF, and ACPI support.

It is the central integration point for the GICv3 irqchip stack. Other files in this group provide optional MSI/ITS/MBI/GICv4/GICv5 pieces, but this file owns the GICv3 distributor/redistributor lifecycle and normal wired interrupt behavior.

## Important APIs and Data Structures

`struct gic_chip_data` is the main singleton controller state. It stores firmware identity, distributor base and physical address, redistributor regions, the `struct rdists` shared with ITS code, the root irqdomain, redistributor stride, quirk flags, RSS support, PPI count, and optional PPI partitions.

`struct redist_region` describes a redistributor MMIO region: virtual base, physical base, and whether it contains a single redistributor.

`struct partition_affinity` maps Device Tree PPI partition fwnodes to CPU masks.

`enum gic_intid_range` classifies hwirqs into SGI, PPI, SPI, EPPI, ESPI, LPI, or invalid ranges. Helpers such as `__get_intid_range()`, `gic_irq_in_rdist()`, `convert_offset_index()`, `gic_dist_base()`, and `gic_dist_base_alias()` route register accesses to the correct distributor or redistributor register window.

`gic_chip` and `gic_eoimode1_chip` are the two irqchip implementations. The split EOI/deactivate mode chip supports `irq_set_vcpu_affinity()` and uses separate priority drop and deactivate operations.

`gic_irq_domain_ops` handles firmware translation, allocation, freeing, domain selection, and PPI affinity extraction.

External init entry points are `IRQCHIP_DECLARE(gic_v3, "arm,gic-v3", gic_of_init)` and ACPI `IRQCHIP_ACPI_DECLARE()` entries for GICv3, GICv4, and version-none distributor records.

## Control Flow

Firmware entry is either `gic_of_init()` or `gic_acpi_init()`. Both map the distributor, validate PIDR2 architecture version, collect redistributor regions, and call `gic_init_bases()`.

`gic_init_bases()` sets global controller state, chooses split EOI/deactivate mode based on hypervisor availability, reads `GICD_TYPER` and optional `GICD_TYPER2`, applies quirks, creates the root irqdomain, allocates percpu redistributor state, records RSS support, and initializes optional MBI support when `GICD_TYPER_MBIS` is present. It then installs `gic_handle_irq()` as the architecture IRQ handler and performs redistributor feature discovery, CPU interface enablement, priority setup, distributor initialization, boot CPU redistributor initialization, NMI support enablement, SMP setup, CPU PM setup, and optional ITS/LPI or GICv2m initialization.

Distributor initialization in `gic_dist_init()` disables the distributor, configures SPIs and ESPIs as non-secure Group 1, disables/deactivates ESPIs, sets priorities and trigger defaults, enables affinity routing and Group 1 delivery, and routes all global interrupts to the boot CPU.

Per-CPU initialization in `gic_cpu_init()` locates the current CPU redistributor with `gic_populate_rdist()`, wakes it with `gic_enable_redist(true)`, configures SGIs/PPIs as Group 1 with default priorities, and initializes CPU system registers through `gic_cpu_sys_reg_init()`. Secondary CPUs enter through the cpuhp callback `gic_starting_cpu()`, which also calls `its_cpu_init()` when LPIs are available.

Interrupt handling starts in `gic_handle_irq()`. It chooses the pseudo-NMI path when supported and the interrupted context had IRQs disabled, otherwise reads IAR, checks NMI priority, performs priority drop and ordering through `gic_complete_ack()`, dispatches to `generic_handle_domain_irq()` or `generic_handle_domain_nmi()`, and deactivates unexpected interrupts.

Domain allocation uses `gic_irq_domain_translate()` to parse Device Tree or ACPI/fwnode specifiers, then `gic_irq_domain_map()` to install percpu handlers for SGI/PPI/EPPI, fasteoi handlers for SPI/ESPI/LPI, NMI setup hooks, and enforced IRQ context handling.

SMP IPI support allocates eight SGIs from the root domain in `gic_smp_init()`. `gic_ipi_send_mask()` batches target CPUs by MPIDR cluster and writes ICC_SGI1R_EL1 with the computed target list.

## Dependencies

The driver depends on ARM GIC register definitions, the common GIC helpers in `irq-gic-common.h`, Linux IRQ domain and irqchip infrastructure, OF and ACPI firmware discovery, CPU hotplug, CPU PM, percpu memory, Arm64 system-register accessors, SMCCC SoC ID reads for NVIDIA T241 detection, and optional ITS, MBI, and GICv2m support.

It calls into `mbi_init()`, `its_init()`, `its_cpu_init()`, `its_lpi_memreserve_init()`, and `gicv2m_init()` when corresponding hardware and configuration are present. It publishes KVM VGIC information through `vgic_set_kvm_info()`.

## Integration Points

The root irqdomain created here is the parent for wired interrupts and for ITS/MBI child MSI domains. It also serves KVM forwarding state through `gic_irq_set_vcpu_affinity()` on the split EOI/deactivate chip.

The `struct rdists` embedded in `gic_data` is shared with the ITS driver. Redistributor feature bits such as `has_vlpis`, `has_rvpeid`, `has_direct_lpi`, `has_vpend_valid_dirty`, `gicd_typer`, and `gicd_typer2` determine whether LPIs and GICv4 features are enabled.

Device Tree integration handles distributor/redistributor MMIO resources, redistributor stride, multiple redistributor regions, PPI partitions, ITS child discovery, and KVM maintenance interrupt/resource information. ACPI integration handles MADT distributor and redistributor/GICC records, GSI domain setup, virtual maintenance interrupt data, and GIC version declarations.

## Risks

The driver is a singleton built around `gic_data`. It assumes one primary GIC instance and global state for quirks, redistributors, irqdomain, and KVM info.

Register access paths are range-sensitive. `convert_offset_index()` must correctly translate normal and extended ranges; mistakes can write the wrong enable, pending, active, priority, config, or router register.

Quirk handling affects core semantics. The NVIDIA T241 alias path changes distributor read bases for SPI/ESPI registers; Cavium errata avoid reserved register reads; ASR adjusts affinity encoding; insecure integration can disable security or forbid pseudo-NMIs.

Pseudo-NMI support depends on consistent priority handling across CPUs, GIC distributor security state, SCR_EL3.FIQ behavior, and PMR synchronization. Incorrect detection can break interrupt masking semantics.

LPI enablement is conditional on both build options and `irqchip.gicv3_nolpi`. If LPI support is disabled or initialization fails, MSI behavior falls back only to GICv2m when configured, not ITS.

ACPI redistributor discovery has mutually exclusive GICR and GICC description models. Disabled but online-capable CPUs can be marked broken because redistributor access cannot be recovered later.

## Test and Build Signals

Build coverage depends on the ARM GICv3 irqchip configuration, with optional paths gated by SMP, CPU PM, ACPI, ITS, MBI, GICv2m, pseudo-NMI, and platform errata options.

Boot logs provide strong signals: SPI/ESPI counts, split EOI/deactivate mode, feature summaries for PPIs/RSS/DirectLPI and GICv4, priority/security state, redistributor discovery per CPU, MBI or ITS initialization messages, and KVM VGIC setup.

Functional validation should include boot on OF and ACPI GICv3 systems, interrupt delivery for SGI/PPI/SPI and extended ranges where available, SMP IPI delivery across affinity clusters including RSS cases, CPU hotplug redistributor setup, CPU suspend/resume restore, irq affinity migration, pseudo-NMI setup/teardown when enabled, KVM maintenance interrupt registration, and LPI/ITS startup when `GICD_TYPER_LPIS` is present.
