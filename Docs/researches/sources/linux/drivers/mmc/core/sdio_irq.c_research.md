# Research: sources/linux/drivers/mmc/core/sdio_irq.c

## Purpose
`sdio_irq.c` manages SDIO function interrupt delivery. It supports hosts with native SDIO IRQ signaling and hosts that require polling, starts/stops IRQ handling as functions claim/release handlers, and dispatches pending interrupts to function drivers.

## Important APIs/data structures
Public APIs are `sdio_claim_irq()`, `sdio_release_irq()`, `sdio_signal_irq()`, and `sdio_irq_work()`. Core state lives in `host->sdio_irqs`, `host->sdio_irq_thread`, `host->sdio_irq_pending`, `host->sdio_irq_work`, `card->sdio_single_irq`, and each `func->irq_handler`.

## Control flow
`sdio_claim_irq()` enables the function bit and master bit in CCCR IENx, stores the handler, starts the card IRQ mechanism, and updates the single-handler optimization. `sdio_release_irq()` clears the handler, decrements/stops the IRQ mechanism, and clears IENx bits. IRQ dispatch either directly invokes a single known handler when signaled or reads CCCR INTx and loops through functions 1-7. A kernel thread polls or waits depending on host capabilities; a work item handles no-thread/native IRQ paths.

## Dependencies
The file depends on SDIO CMD52 access, MMC host claiming, kernel threads, workqueues, wait/scheduler APIs, host callbacks `enable_sdio_irq()` and `ack_sdio_irq()`, and card quirks for broken IRQ polling.

## Integration points
SDIO client drivers call `sdio_claim_irq()` after enabling their function. Host drivers call or trigger `sdio_signal_irq()`/work paths for native interrupts. `sdio.c` suppresses interrupt processing while cards are suspended and wakes the IRQ thread on resume.

## Risks
Handlers run while the host is claimed and must be quick and avoid claiming/releasing the host themselves. Polling frequency adapts to activity but can still affect latency/power. Broken-card workarounds include a dummy CMD52 read. Incorrect reference counting of `host->sdio_irqs` can leave IRQs enabled or threads running.

## Test/build signals
Build `sdio_irq.o`; test with native-IRQ and polling hosts. Signals include function IRQ callbacks firing, no callbacks while suspended, proper thread start/stop on first/last claim, single-handler fast path behavior, and clean release on driver unbind.
