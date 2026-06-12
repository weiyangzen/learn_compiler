# Research: sources/linux/drivers/irqchip/irq-gic-v5-irs.c

## Purpose

This file initializes and manages GICv5 Interrupt Routing Service (IRS) blocks. IRS instances own LPI interrupt state table (IST) configuration, CPU IAFFID affinity mappings, SPI routing/configuration support, and discovery of child GICv5 ITS blocks. It supports both device tree and ACPI probing.

## Important APIs and Data Structures

- `struct gicv5_irs_chip_data` is the per-IRS state object defined in `arm-gic-v5.h`; this file fills `irs_base`, SPI range fields, flags, fwnode, list entry, and `spi_config_lock`.
- `per_cpu_irs_data` maps each CPU to its connected IRS, while `cpu_iaffid` maps each CPU to its IRS IAFFID.
- `irs_nodes` is the global list of initialized IRS blocks.
- `gicv5_irs_enable()` initializes the global IST on the first IRS after probing.
- `gicv5_irs_iste_alloc()` allocates two-level IST L2 tables on demand for an LPI.
- `gicv5_irs_register_cpu()` enables a PE in the IRS for a CPU IAFFID.
- `gicv5_spi_irq_set_type()` updates IRS SPI trigger mode.
- `gicv5_irs_lookup_by_spi_id()` finds the IRS that owns an SPI ID.
- `gicv5_irs_of_probe()` and `gicv5_irs_acpi_probe()` discover IRS blocks from firmware.

## Control Flow

Firmware probing creates one `gicv5_irs_chip_data` per IRS. The DT path scans children compatible with `arm,gic-v5-irs`, maps the `ns-config` register region, applies non-coherent attributes from `dma-noncoherent`, parses `cpus` and `arm,iaffids`, and calls `gicv5_irs_init()`. The ACPI path parses `ACPI_MADT_TYPE_GICV5_IRS`, maps the fixed 64 KiB config region, applies non-coherent flags, scans GICC subtables for matching IRS IDs and IAFFIDs, and initializes the same common IRS state.

`gicv5_irs_init()` verifies LPI support, records per-IRS SPI ranges, initializes global properties from the first IRS, creates the global LPI domain via `gicv5_init_lpi_domain()`, and appends the IRS to `irs_nodes`. Later `gicv5_irs_enable()` reads IRS ID registers and configures either a linear IST or a two-level IST. Linear mode allocates one zeroed IST allocation; two-level mode allocates an L1 table and records L2 size/bits in `gicv5_global_data.ist` for later on-demand allocation.

CPU enablement calls `gicv5_irs_register_cpu()`, which looks up the CPU IAFFID, selects the PE in `IRS_PE_SELR`, validates it, writes `IRS_PE_CR0_DPS`, and waits for completion. SPI type changes select the SPI by ID, wait for a valid selection, write `IRS_SPI_CFGR_TM`, and wait for the operation to complete under `spi_config_lock`.

## Dependencies

The code depends on GICv5 register definitions and shared globals in `linux/irqchip/arm-gic-v5.h`, MMIO accessors, ACPI MADT structures, OF address and CPU phandle parsing, cache maintenance helpers for non-coherent IRSes, and global LPI/ITS helpers such as `gicv5_init_lpis()`, `gicv5_init_lpi_domain()`, `gicv5_free_lpi_domain()`, `gicv5_its_of_probe()`, and `gicv5_its_acpi_probe()`.

## Integration Points

The GICv5 core calls IRS probing before enabling LPIs and routing. Per-CPU IRS data is consumed by CPU registration and IST allocation. SPI IRQ code can use `gicv5_irs_lookup_by_spi_id()` and `gicv5_spi_irq_set_type()` to bind and configure SPIs. `gicv5_irs_its_probe()` bridges IRS discovery to GICv5 ITS discovery, choosing OF or ACPI based on `acpi_disabled`. `gicv5_irs_remove()` tears down global LPI state and all IRS mappings on failure paths.

## Risks

IST sizing is sensitive to ID register interpretation, page-size support, and physically contiguous allocations. Non-coherent IRSes require explicit cache clean/invalidate sequences for IST memory and table entries; missing a barrier or cache operation can leave hardware seeing stale state. IAFFID firmware data must match CPU topology, otherwise CPU registration fails. The first IRS defines architecture-wide global properties, so inconsistent IRS ID registers would be hazardous. Some allocation failures after global state changes require full removal to avoid partial IRS/LPI state.

## Test and Build Signals

Build signals include availability of GICv5 register definitions, ACPI GICv5 IRS MADT structures, and OF support for `arm,gic-v5-irs`. Runtime signals include IRS detection logs with SPI ranges, successful IAFFID parsing, successful `gicv5_irs_enable()` with IST initialization, no timeout from `gicv5_wait_for_op_atomic()`, successful CPU PE registration, and child ITS probing through `gicv5_irs_its_probe()`.
