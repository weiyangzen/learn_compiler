# Research: sources/linux/include/linux/irqchip/arm-gic-v3.h

## Purpose
This header is the ARM GICv3/GICv4 register and helper definition set. It describes distributor, redistributor, ITS, virtual LPI, CPU-interface, and SGI register layouts plus initialization hooks for ITS/LPI/MBI support.

## Important APIs and Data Structures
It defines extensive `GICD_*`, `GICR_*`, `GITS_*`, and `ICC_*` register offsets and bitfields, LPI property bits, ITS command encodings, ITS error codes, `GIC_IRQ_TYPE_LPI`, and `struct rdists`. APIs include `its_lpi_memreserve_init()`, `its_cpu_init()`, `its_init()`, `mbi_init()`, and inline `gic_enable_sre()`.

## Control Flow
GICv3 initialization configures distributor and redistributors, enables system-register access with `gic_enable_sre()`, initializes LPI/ITS state, and programs tables using cacheability/shareability macros. Runtime paths use register definitions for interrupt enable, pending, active, routing, SGI, LPI, and virtual interrupt operations.

## Dependencies
The header depends on ARM architecture GICv3 system-register accessors from `asm/arch_gicv3.h`, IRQ domains, fwnodes, pages, cpumasks, raw spinlocks, and MMIO access conventions.

## Integration Points
It integrates ARM GICv3 irqchip drivers with generic IRQ domains, MSI/ITS LPI allocation, KVM virtual interrupt support, CPU hotplug, and architecture entry/SGI handling.

## Risks
Register fields are architecture ABI; wrong shifts or cacheability/shareability encodings can corrupt interrupt tables or lose LPIs. `gic_enable_sre()` must verify that SRE actually becomes enabled.

## Test/Build Signals
Builds should cover GICv3, ITS, LPI, virtualization, and MBI users. Runtime tests should verify distributor/redistributor discovery, SRE enablement, SPI/PPI/SGI delivery, LPI/MSI delivery, ITS command completion, and CPU hotplug redistributor state.
