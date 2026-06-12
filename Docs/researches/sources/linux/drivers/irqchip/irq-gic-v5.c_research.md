# Research: sources/linux/drivers/irqchip/irq-gic-v5.c

## Purpose
This file is the core GICv5 interrupt controller driver. It initializes CPU interface state, creates PPI/SPI/LPI/IPI irqdomains, dispatches interrupts by hardware type, implements irqchip operations for each type, and connects OF/ACPI probe to IRS, ITS, and KVM integration.

## Important APIs/Data Structures
`gicv5_global_data` is the shared controller state imported by the GICv5 subsystem. The file keeps `pri_bits`, an LPI IDA, and `num_lpis`. It defines separate irqchips for PPI, SPI, LPI, and IPI handling and separate irqdomain ops for PPI, SPI, LPI, and IPI domains. `gicv5_hwirq_init()` programs priority and affinity for SPI/LPI interrupts using GIC instructions.

## Control Flow
Early setup creates LPI, PPI, SPI, and IPI domains, reads CPU-interface priority/ID width, starts the boot CPU interface, registers the top-level IRQ handler, enables IRS state, installs SMP IPI ranges, and probes ITS instances. Runtime dispatch reads a GICv5 interrupt acknowledge value, synchronizes activation, decodes the interrupt type and ID, and hands it to the matching irqdomain. IRQ allocation programs per-type handlers: PPIs are percpu, SPIs and LPIs are fasteoi, and IPIs are layered over the LPI parent domain.

## Dependencies
The driver depends on ARM64 system register access, GICv5 architectural instructions, cpuhotplug, irqdomain and IDA allocation, `arm-gic-v5.h`, `arm-vgic-info.h`, IRS helpers, ITS probe hooks, ACPI IORT, and optional KVM support.

## Integration Points
`IRQCHIP_DECLARE(gic_v5, "arm,gic-v5", ...)` provides OF entry. ACPI entry parses `ACPI_MADT_TYPE_GICV5_IRS`, allocates the GSI domain handle, initializes IRS, and installs `ACPI_IRQ_MODEL_GIC_V5`. `gicv5_global_data.lpi_domain` is consumed by ITS and IPI creation. KVM setup exports maintenance IRQ information when virtualization is available.

## Risks
PPI trigger mode is not configurable and must match hardware HMR state. SPI/LPI affinity depends on IRS CPU-to-IAffID translation. LPI allocation is bounded by `num_lpis`; missing LPI-domain initialization prevents IPI setup. Ordering barriers around mask/unmask, acknowledge, and EOI are architecturally important and regressions could cause stuck or reordered interrupts.

## Test/Build Signals
Build requires ARM64 GICv5 definitions and related IRS/ITS objects. Runtime signals include successful IRQ handler installation, cpuhotplug startup callbacks, visible ITS probing, working SMP IPIs, successful ACPI or OF probe, and no warnings about missing FEAT_GCIE or uninitialized LPI domains.
