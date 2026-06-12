# Research: sources/linux/include/linux/irqchip/arm-gic-v5.h

## Purpose
This header defines ARM GICv5 register fields, table formats, global chip state, IRS/ITS helper functions, and LPI configuration structures.

## Important APIs and Data Structures
It defines GICv5 HWIRQ encodings, architected PPI IDs, table cache/shareability attributes, IRS/ITS/IWB register offsets and bitfields, global `struct gicv5_chip_data`, `struct gicv5_irs_chip_data`, `struct gicv5_vpe`, `struct gicv5_its_devtab_cfg`, and `struct gicv5_its_itt_cfg`. APIs include LPI domain init/free, IRS OF/ACPI probe/remove/enable, CPU IAFFID registration, SPI type setting, IST entry allocation, IRS sync, LPI init/deinit, and ITS OF/ACPI probe.

## Control Flow
Probe paths discover IRS/ITS blocks, populate global domains for PPI/SPI/LPI/IPI, configure table formats, register CPUs, enable IRS state, and synchronize operations with polling helpers such as `gicv5_wait_for_op()`.

## Dependencies
The header depends on `linux/iopoll.h`, ARM cache/SMP/sysreg headers, fwnodes, IRQ domains, MMIO access, raw spinlocks, and endian-specific table entries.

## Integration Points
It integrates GICv5 interrupt routing with generic IRQ domains, ACPI/OF discovery, LPI/MSI setup, CPU registration, and KVM-facing VPE residency state.

## Risks
The file is register-layout heavy and timeout-based; bad masks or polling conditions can hang initialization or report false idle. Table address masks intentionally omit shifts in some entries, so generic address helpers must not be assumed.

## Test/Build Signals
Builds should cover GICv5 OF and ACPI paths. Runtime validation should include IRS enable/sync, SPI/PPI/LPI mapping, ITS table setup, IAFFID lookup, wait-for-operation timeout handling, and CPU hotplug registration.
