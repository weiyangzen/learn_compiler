# Research: sources/linux/drivers/irqchip/irq-ath79-cpu.c

## Purpose
This file implements the ATH79 CPU interrupt dispatch glue for Qualcomm/Atheros AR7xxx-style MIPS systems.

## Important APIs/data structures
The main data item is `irq_wb_chan[8]`, mapping CPU interrupt pending bits to write-buffer flush channels for selected lines. Important routines are `plat_irq_dispatch()` and `ar79_cpu_intc_of_init()`.

## Control flow
`plat_irq_dispatch()` reads MIPS CPU interrupt pending state, selects the highest-priority pending CPU interrupt, optionally flushes a write-buffer channel, and dispatches it with `do_IRQ()`. Device-tree init calls the MIPS CPU IRQ initialization helper for the `qca,ar7100-cpu-intc` compatible.

## Dependencies
The file depends on Linux interrupt and IRQCHIP declarations, OF matching, MIPS CPU IRQ helpers from `asm/irq_cpu.h`, and ATH79 platform helpers for pending interrupt and write-buffer handling.

## Integration points
`IRQCHIP_DECLARE(ar79_cpu_intc, "qca,ar7100-cpu-intc", ...)` hooks the controller into early DT IRQ initialization. `plat_irq_dispatch()` is an architecture-level MIPS entry point used by the exception path.

## Risks
Priority ordering and write-buffer flush mapping affect interrupt correctness and device ordering. A wrong pending-bit interpretation can dispatch the wrong CPU IRQ or miss one. This file is platform-specific and assumes ATH79 helper semantics.

## Test/build signals
Build is controlled through `CONFIG_ATH79`. Runtime signals include successful CPU IRQ initialization, normal timer/peripheral interrupt delivery, correct write-buffer flush behavior for mapped channels, and no spurious CPU interrupt loops.
