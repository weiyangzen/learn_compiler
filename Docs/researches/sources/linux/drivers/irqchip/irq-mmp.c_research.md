# Research: sources/linux/drivers/irqchip/irq-mmp.c

## Purpose
This file implements Marvell MMP/PXA interrupt controller support, including primary ICU handling for MMP, MMP2, and MMP3, plus cascaded MMP2 mux interrupt controllers.

## Important APIs/Data Structures
`struct icu_chip_data` stores per-controller IRQ count, virtual base, cascade IRQ, status/mask registers, route configuration masks, optional PMIC clear metadata, and domain. `struct mmp_intc_conf` describes SoC-specific route enable/disable fields. `icu_irq_chip` implements mask, mask-ack, and unmask.

## Control Flow
Primary initialization maps ICU registers, creates a linear domain, pre-creates mappings for each hwirq, stores configuration fields, and installs either `mmp_handle_irq()` or `mmp2_handle_irq()` as the top-level handler. Those handlers read the active interrupt selector register and forward the selected hwirq. Mux initialization uses offsets from a nonstandard `reg` property, creates another linear domain, maps each hwirq, optionally records a PMIC-clear hwirq, and chains `icu_mux_irq_demux()` to the parent. Mask/unmask either programs per-interrupt route registers on ICU0 or bit masks on cascaded mux blocks.

## Dependencies
It uses OF address/IRQ parsing, irqdomains, generic IRQ mappings, ARM exception handlers, MMIO accessors, and an external `mmp2_clear_pmic_int()` hook under `CONFIG_CPU_MMP2`.

## Integration Points
`IRQCHIP_DECLARE` registers `"mrvl,mmp-intc"`, `"mrvl,mmp2-intc"`, `"marvell,mmp3-intc"`, and `"mrvl,mmp2-mux-intc"`. Mux nodes must have a primary ICU already initialized because their registers are offsets from `mmp_icu_base`.

## Risks
The driver relies on contiguous virq allocation and stores `virq_base`. The mux handler dispatches via `generic_handle_irq(virq_base + n)`, so noncontiguous mappings would break. Several globals mean controller ordering matters.

## Test/Build Signals
Signals include active selector dispatch, successful pre-mapping of all hwirqs, MMP3 secondary ICU masking, mux demultiplexing through cascade IRQs, and PMIC clear handling when configured.
