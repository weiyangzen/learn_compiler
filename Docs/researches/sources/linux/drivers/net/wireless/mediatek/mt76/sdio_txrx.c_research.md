# Research: sources/linux/drivers/net/wireless/mediatek/mt76/sdio_txrx.c

## Purpose
This file implements SDIO data-plane transfer for mt76: reading aggregated RX packets, batching TX packets into SDIO writes, managing PSE/PLE scheduling quotas, responding to SDIO interrupts, and detecting empty TX queues.

## Important APIs/Data Structures
Exports include `mt76s_txrx_worker`, `mt76s_sdio_irq`, and `mt76s_txqs_empty`. Internal helpers include `mt76s_rx_run_queue`, `mt76s_rx_handler`, `mt76s_tx_run_queue`, `mt76s_tx_pick_quota`, and `mt76s_refill_sched_quota`. It uses `struct mt76s_intr`, `struct mt76_sdio::sched`, `struct mt76_queue`, and SDIO data ports `MCR_WRDR`/`MCR_WTDR1`.

## Control Flow
The SDIO IRQ disables device interrupts and schedules the TX/RX worker. The worker loops while it makes progress: it drains data and MCU TX queues subject to quotas, writes batched packets, parses IRQ state, reads RX data blocks, builds SKBs, schedules the net worker, and re-enables interrupts when idle. TX completion is marked by setting queue entries `done` and scheduling the status worker.

## Dependencies
Dependencies include SDIO host APIs, `sdio.h`, mt76 queue state, worker scheduling, tracepoints, and driver `rx_check`/`rx_skb` behavior.

## Integration Points
It sits below the shared mt76 TX scheduler and above SDIO hardware ports. It feeds RX SKBs to `sdio.c` net worker queues and signals status processing for completed TX entries.

## Risks
The file relies on accurate interrupt parser output. Incorrect RX lengths can walk past buffers; wrong quota accounting can stall TX or overrun firmware queues. Interrupt masking around the worker is critical for avoiding lost wakeups.

## Test/Build Signals
Runtime signals include TX/RX progress after SDIO IRQs, no `bus_hung` flags, no SDIO read/write error logs, status worker completions, and successful suspend/reset waits when TX queues empty.
