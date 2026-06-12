# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x02_mmio.c

## Purpose
MMIO/PCI shared DMA, interrupt, pre-TBTT, TX cleanup, MAC start, and watchdog reset implementation for mt76x02 devices.

## Important APIs/Data Structures
Important APIs are `mt76x02_dma_init`, `mt76x02_dma_disable`, `mt76x02_mac_start`, `mt76x02_irq_handler`, `mt76x02_rx_poll_complete`, `mt76x02_wdt_work`, and `mt76x02_reconfig_complete`. It owns TX status kfifo setup, NAPI handlers, TX worker, pre-TBTT tasklet, and watchdog reset sequencing.

## Control Flow
DMA init allocates TX/RX/MCU queues, attaches mt76 DMA, enables interrupts, and starts TX NAPI. IRQ handler acknowledges masked interrupts, disables active sources, schedules RX/TX NAPI, pre-TBTT beacon tasklet, TBTT multicast queue kicking, TX status polling, and DFS tasklet. Watchdog detects stuck TX DMA or MCU timeout, quiesces queues/tasklets/NAPI, optionally restarts firmware and mac80211, resets queues, restarts MAC, and re-enables work.

## Dependencies
Depends on mt76 DMA/NAPI/worker core, Linux IRQ/tasklet/NAPI APIs, shared MAC/beacon/DFS/MCU helpers, register definitions, and tracepoints.

## Integration Points
Used by the mt76x2 PCI driver and other MMIO variants. It bridges hardware interrupts to mt76/mac80211 queue scheduling and shared beacon/DFS/TX status logic.

## Risks
Reset flow is high-risk: ordering of queue cleanup, key PN sync, MCU restart, interrupt masks, and mac80211 restart must be correct. TX hang thresholds may miss or over-trigger. Pre-TBTT work runs in atomic/tasklet context constraints.

## Test/Build Signals
Build requires MMIO mt76 support, DMA helpers, trace definitions, and NAPI APIs. Runtime signals include IRQ activity, TX/RX queue progress, beacon/DFS events, watchdog reset counter, and successful recovery after induced TX/MCU stalls.
