# Research: sources/linux/drivers/irqchip/irq-dw-apb-ictl.c

## Purpose
This file implements the Synopsys DesignWare APB interrupt controller. It can operate as a primary root interrupt controller or as a cascaded child under a parent IRQ.

## Important APIs/Data Structures
The primary mode uses global `dw_apb_ictl_irq_domain`. The driver creates a linear IRQ domain, allocates 32-line generic chips, and configures each chip's base to the low/high register window by offsetting `APB_INT_BASE_OFFSET`.

## Control Flow
Init determines root versus cascaded mode from the presence of a parent node, maps resources, masks and enables all synthesized interrupt lines, discovers the actual IRQ count by reading enable registers, creates the domain, allocates generic chips, configures mask/unmask and resume callbacks, then installs either root or chained handling. Dispatch scans each 32-line chip's final status register and handles all set bits.

## Dependencies
It depends on OF resources, request_mem_region/ioremap, generic IRQ chips, chained IRQ helpers, and optional PM resume support.

## Integration Points
It binds `snps,dw-apb-ictl`. Root mode uses custom hierarchical allocation ops; cascaded mode uses `irq_generic_chip_ops` and a parent interrupt parsed from DT.

## Risks
The root handler calls `generic_handle_domain_irq(d, hwirq)` without adding `gc->irq_base`, unlike the cascaded handler; this matches root-domain assumptions but is sensitive if scanning multiple chips. IRQ count probing depends on write/read behavior of synthesized enable bits.

## Test/Build Signals
Runtime signals include successful resource reservation, discovered nonzero IRQ count, generic-chip allocation, proper chained parent registration when cascaded, and PM resume restoring enable and mask registers.
