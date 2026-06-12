# Research: sources/linux/drivers/net/wireless/ath/wil6210/interrupt.c

## Purpose

`interrupt.c` manages wil6210 interrupt masking, unmasking, dispatch, interrupt moderation programming, HALP signaling, and IRQ allocation. It supports both legacy DMA and enhanced DMA, and both single/shared IRQ and three-MSI layouts.

## Important APIs and Data Structures

- `wil_mask_irq()` and `wil_unmask_irq()` globally mask/unmask pseudo, RX, TX, and MISC interrupt sources.
- `wil6210_unmask_irq_rx()`, `wil6210_unmask_irq_tx()`, `wil6210_unmask_irq_rx_edma()`, and `wil6210_unmask_irq_tx_edma()` are called by NAPI completion paths.
- `wil_configure_interrupt_moderation()` and `wil_configure_interrupt_moderation_edma()` program interrupt coalescing thresholds.
- IRQ handlers include legacy/EDMA RX and TX handlers, `wil6210_irq_misc()`, `wil6210_irq_misc_thread()`, `wil6210_hardirq()`, and `wil6210_thread_irq()`.
- `wil6210_init_irq()` chooses handler functions and requests IRQs; `wil6210_fini_irq()` masks and frees them.
- `wil6210_set_halp()`, `wil6210_clear_halp()`, and `wil6210_mask_halp()` coordinate host access low-power voting.

## Control Flow

Single-IRQ operation enters `wil6210_hardirq()`, reads the pseudo-cause register, masks pseudo interrupts, dispatches real RX/TX/MISC handlers, and either unmasks immediately or wakes the threaded handler. Three-MSI operation requests separate TX, RX, and MISC IRQs; TX/RX handlers schedule NAPI and MISC can wake a thread. RX/TX handlers mask their source, read and clear the ICR, schedule NAPI if firmware and NAPI are ready, and leave unmasking to NAPI completion. MISC handles firmware-ready mailbox setup, HALP completion, mailbox events, and firmware errors; the threaded half performs core dump, userspace notification, platform crash notification, recovery scheduling, and WMI event receive.

## Dependencies

The file depends on Linux IRQ APIs, NAPI scheduling, tracepoints from `trace.h`, WMI mailbox receive, firmware recovery and core dump helpers, register definitions, and status bits in `wil6210_priv`. EDMA behavior depends on the TX/RX ops table initialized by `main.c`.

## Integration Points

`pcie_bus.c` calls IRQ init/fini during PCI enable/disable. `netdev.c` NAPI poll functions unmask RX/TX sources after processing. `main.c` masks interrupts during reset, clears IRQs, handles HALP vote/unvote, and selects TX/RX ops. `ethtool.c` changes interrupt moderation values that are programmed here.

## Risks

Interrupt ordering is sensitive: real ISR sources must be masked while being handled or hardware may malfunction. Firmware-error handling clears `wil_status_fwready` and crosses from hard IRQ into threaded work, so recovery state races must remain controlled. HALP interrupts are intentionally handled while some misc sources are masked, making mask-debug logic special-case HALP. EDMA and legacy register paths must remain synchronized with `wil->use_enhanced_dma_hw`.

## Test and Build Signals

Build signals include valid register macros and IRQ API compatibility. Runtime signals are successful request/free for single IRQ and three-MSI modes, RX/TX NAPI scheduling under load, MISC WMI event delivery, firmware-ready completion, firmware-error uevents/recovery, HALP vote completion, and no repeated spurious IRQ or masked-IRQ diagnostics.
