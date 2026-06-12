# Research: sources/linux/drivers/irqchip/irq-xtensa-mx.c

## Purpose
This file implements the Xtensa MX interrupt distributor. It extends the built-in Xtensa interrupt model with external interrupt routing, IPI handling, per-CPU enable cache, and affinity programming.

## Important APIs/Data Structures
Per-CPU `cached_irq_mask` tracks enabled local interrupt bits. `xtensa_mx_irq_chip` implements enable/disable, mask/unmask, ack, software retrigger, and affinity. `xtensa_mx_irq_domain_ops` maps IPI hwirqs specially and delegates other mappings to shared Xtensa IRQ helpers.

## Control Flow
DT or legacy init creates a root domain, sets it as default, initializes the local interrupt enable mask, and routes all external interrupts to CPU0. Mapping hwirqs below `HW_IRQ_IPI_COUNT` installs per-CPU IPI handling; others become single-target and use normal Xtensa mapping. Mask/unmask decides whether to program MX external enable registers (`MIENG`/`MIENGSET`) or local `intenable`. Affinity writes `MIROUT`.

## Dependencies
The driver depends on Xtensa architecture helpers, MX special registers, shared `xtensa_irq_map()` and `xtensa_irq_domain_xlate()`, irqdomain, and CPU masks.

## Integration Points
Compatible string is `cdns,xtensa-mx`. The file also exposes `secondary_init_irq()` and `xtensa_mx_init_legacy()` for architecture startup paths.

## Risks
Affinity uses `cpumask_any_and()` without checking for an empty result before building `1u << cpu`. External IRQ numbering depends on `xtensa_get_ext_irq_no()` and MX base constants. Per-CPU cached enable state must remain consistent with hardware `intenable`.

## Test/Build Signals
Build signal is early `IRQCHIP_DECLARE` plus legacy init exports. Runtime validation includes IPI delivery, external interrupt mask/unmask, software retrigger only for software interrupts, and affinity routing.
