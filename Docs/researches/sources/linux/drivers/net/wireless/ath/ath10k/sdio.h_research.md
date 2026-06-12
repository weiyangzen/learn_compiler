# Research: sources/linux/drivers/net/wireless/ath/ath10k/sdio.h

## Purpose
Defines SDIO mailbox constants, CCCR register bits, interrupt register mirrors, request/RX packet state, and the `struct ath10k_sdio` private bus context used by `sdio.c`.

## Important APIs/Data Structures
Important definitions include mailbox base/width constants, maximum SDIO buffer/request counts, HTC mailbox IDs, GMBOX addresses, async IRQ mode bits, sleep-state enum `sdio_mbox_state`, and register helpers for drive strength. Main structures are `ath10k_sdio_bus_request`, `ath10k_sdio_rx_data`, `ath10k_sdio_irq_proc_regs`, `ath10k_sdio_irq_enable_regs`, `ath10k_sdio_irq_data`, `ath10k_mbox_info`, and `ath10k_sdio`.

## Control Flow
The header does not execute control flow. It encodes state consumed by `sdio.c`: free request queues feed async writes, RX packet arrays describe mailbox fetch batches, IRQ mirrors serialize register updates under a mutex, and mailbox sleep state drives timer/workqueue behavior.

## Dependencies
Depends on ath10k HTC endpoint IDs, Linux SDIO constants, list/skb/workqueue/timer primitives, mutexes, spinlocks, and completion objects supplied through included ath10k/core kernel headers.

## Integration Points
`ath10k_sdio_priv()` casts `ar->drv_priv` to the SDIO private structure, making the header the bridge between generic ath10k core allocation and the SDIO backend. The mailbox constants must align with target firmware mailbox and host-interest expectations.

## Risks
Changing sizes or limits affects allocation, IRQ fetch loops, and bundle processing. The comment on `ATH10K_SDIO_MAX_BUFFER_SIZE` shows uncertainty, and incorrect mailbox geometry can break firmware boot or corrupt HTC traffic. The TODO on request metadata in `skb->cb` indicates technical debt around request ownership.

## Test/Build Signals
Compile validation comes from `sdio.c`. Runtime signals include successful mailbox setup, no RX allocation overflows, stable async request recycling, and correct interrupt enable/status register access across supported SDIO chip revisions.
