# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_hif_dpmaif_tx.c

## Purpose
This file implements the t7xx DPMAIF uplink transmit path. It queues SKBs from the WWAN netdev layer, converts them into hardware DRB descriptors, maps payload memory for DMA, pushes descriptor counts to DPMAIF hardware, releases completed descriptors, and reports queue full/available state back to upper layers.

## Important APIs/data structures
Important public functions are `t7xx_dpmaif_tx_send_skb`, `t7xx_dpmaif_tx_thread_init`, `t7xx_dpmaif_tx_thread_rel`, `t7xx_dpmaif_txq_init`, `t7xx_dpmaif_txq_free`, `t7xx_dpmaif_irq_tx_done`, `t7xx_dpmaif_tx_stop`, and `t7xx_dpmaif_tx_clear`. Internally, `struct dpmaif_tx_queue` owns a DRB ring, a parallel `struct dpmaif_drb_skb` tracking array, a pending SKB queue, a workqueue for TX completion, a push kthread, ring indices, spinlock, and atomic budget/processing fields. DRBs are either message descriptors or payload descriptors.

## Control flow
`t7xx_dpmaif_tx_send_skb` checks descriptor budget, records the TX queue number in `T7XX_SKB_CB`, enqueues the SKB, and wakes the hardware push thread. The push thread resumes runtime PM, disables PCIe sleep, drains queued SKBs in bursts, maps the linear data and page fragments, writes message/payload DRBs, updates the hardware descriptor count, then re-enables sleep. TX done interrupts queue `t7xx_dpmaif_tx_done`, which resumes the device, reads hardware read indices, releases completed SKBs/DMA mappings, clears done interrupts, and unmasks UL queue interrupts when the ring is drained.

## Dependencies
The file depends on Linux DMA mapping, SKB, workqueue, kthread, runtime PM, and locking APIs. Hardware-facing helpers come from `t7xx_dpmaif.h`/`t7xx_hif_dpmaif.h`, and PCIe sleep control comes from `t7xx_pci.h`.

## Integration points
The netdev path calls `t7xx_dpmaif_tx_send_skb`. Queue state notifications invoke `dpmaif_callbacks.state_notify`, which `t7xx_netdev.c` uses to stop or wake netdev queues. Modem state and DPMAIF init paths call the queue init, stop, clear, and free helpers.

## Risks
The DRB ring has several race-sensitive indices guarded by `tx_lock` plus atomic budget fields; mismatched updates can double-free SKBs, leak DMA mappings, or corrupt descriptors. `frag_list` is explicitly unsupported and only warns, so higher layers must not rely on chained SKB transmission. Runtime PM or PCIe sleep failures can stall pushes or completions. Error recovery in `t7xx_dpmaif_add_skb_to_ring` must unwind only descriptors already mapped.

## Test/build signals
Useful signals include successful module build, transmit under scatter-gather SKBs, TX queue stop/wake behavior under budget pressure, no DMA API warnings, no stuck `tx_processing` during stop, and clean recovery across modem reset and runtime suspend/resume.
