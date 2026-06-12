# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_irq.c

## Purpose
Manages queue-pair interrupts, NAPI polling, MSI-X moderation, CPU affinity hints, and adaptive RX interrupt coalescing for NIC TX/RX queues.

## Important APIs/Data Structures
Exports `hinic3_qps_irq_init()` and `hinic3_qps_irq_uninit()`. Uses `struct hinic3_irq_cfg` to bind a netdev queue, IRQ vector, MSI-X entry, NAPI instance, affinity mask, TXQ, RXQ, and event counter. RX adaptive moderation uses Linux `dim` and RX queue `dim.work`.

## Control Flow
Initialization fills one IRQ config per active queue pair, assigns CPU affinity, adds/enables NAPI, programs interrupt moderation, requests the IRQ, binds NAPI to netdev RX/TX queues, enables MSI-X auto-mask, and unmasks the vector. IRQ handler clears resend state, increments event count, and schedules NAPI. NAPI polls TX then RX, completes when under budget, samples DIM, and unmasks MSI-X. DIM work computes a profile and writes updated moderation to firmware.

## Dependencies
Depends on Linux NAPI, IRQ, affinity, and DIM APIs; `hinic3_hw_comm` interrupt config; `hinic3_hwif` MSI-X helpers; and TX/RX poll functions from `hinic3_tx.h` and `hinic3_rx.h`.

## Integration Points
`hinic3_netdev_ops.c` calls these during channel open/close. Interrupt coalescing defaults are allocated in `hinic3_main.c`. RX queues store a backpointer to their IRQ config for use by RX/TX paths and timeout diagnostics.

## Risks
The error unwind must remove NAPI, disable vectors, clear auto-mask, free IRQs, and stop DIM work for every initialized queue. The uninit path mirrors init but depends on `q_params.num_qps` still matching active IRQ configs. Adaptive coalescing writes firmware settings asynchronously, so queue teardown must disable work.

## Test/Build Signals
Network traffic should drive IRQ, NAPI, and DIM counters. Open/close loops validate uninit. CPU affinity hints and `netif_queue_set_napi()` require target kernel support.
