# Research: sources/linux/drivers/irqchip/irq-bcm7120-l2.c

## Purpose
This file implements Broadcom BCM7120-style and BCM3380-style Level 2 interrupt controllers. It supports one or more parent interrupts, one or more 32-bit child words, forwarded interrupt masks, and wake-capable cascaded IRQs.

## Important APIs/Data Structures
`struct bcm7120_l2_intc_data` stores register mappings, enable/status offsets, IRQ domain, wake flag, forwarded masks, per-parent L1 data, and optional map-mask property. `struct bcm7120_l1_intc_data` associates each parent IRQ with per-word `irq_map_mask[]`.

## Control Flow
Probe counts parent IRQs, maps registers using either the BCM7120 or BCM3380 layout function, initializes each parent chained handler, creates a linear domain backed by generic IRQ chips, and configures mask/unmask/ack/suspend/resume operations. The chained handler reads status and mask cache under the generic-chip lock, intersects with the parent-specific map mask, and dispatches set hwirqs.

## Dependencies
It depends on OF platform irqchip registration, generic IRQ chips, chained IRQ helpers, endian-aware generic-chip flags for MIPS, and DT properties `brcm,int-fwd-mask`, `brcm,int-map-mask`, and `brcm,irq-can-wake`.

## Integration Points
It binds `brcm,bcm7120-l2-intc` and `brcm,bcm3380-l2-intc`. BCM7120 uses one mapped block with enable/status offsets; BCM3380 maps enable/status pairs independently. Parent interrupts cascade into the same child domain.

## Risks
The BCM7120 path requires a correctly sized `brcm,int-map-mask`. Forwarded interrupts are initially enabled in hardware and excluded from normal child use. Multi-parent mapping depends on each parent mask covering the intended child bits.

## Test/Build Signals
Runtime signals include the "registered BCM7120 L2" or "registered BCM3380 L2" log with parent IRQ count, no invalid map-mask errors, correct dispatch from each parent IRQ, and suspend/resume restoring mask cache and wake-active bits.
