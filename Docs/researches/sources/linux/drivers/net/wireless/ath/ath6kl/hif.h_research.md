# Research: sources/linux/drivers/net/wireless/ath/ath6kl/hif.h

## Purpose

`hif.h` defines the common Host Interface contract for ath6kl. It describes mailbox address layout, transfer flag encoding, bus requests, scatter-gather requests, interrupt register shadows, the `ath6kl_device` bridge object, and the HIF operation table implemented by bus-specific drivers.

## Important APIs and Data Structures

Transfer flags combine direction (`HIF_READ`, `HIF_WRITE`), execution mode (`HIF_SYNCHRONOUS`, `HIF_ASYNCHRONOUS`), data mode (`HIF_BYTE_BASIS`, `HIF_BLOCK_BASIS`), and address mode (`HIF_FIXED_ADDRESS`, `HIF_INCREMENTAL_ADDRESS`). Common macros such as `HIF_WR_ASYNC_BLOCK_INC` and `HIF_RD_SYNC_BLOCK_FIX` encode frequently used combinations.

`struct bus_request` tracks a low-level transfer and optional associated HTC packet or scatter request. `struct hif_scatter_req` describes a bundled transfer, completion callback, status, entries, optional scatterlist array, virtual DMA bounce buffer, and flexible array of `hif_scatter_item`. `struct ath6kl_irq_proc_registers` and `struct ath6kl_irq_enable_reg` mirror target interrupt status/enable registers. `struct ath6kl_device` links HIF interrupt state to `struct htc_target` and `struct ath6kl`. `struct ath6kl_hif_ops` is the bus provider interface for read/write, IRQ, scatter, suspend/resume, diagnostic, BMI, power, stop, and pipe operations.

## Control Flow

This header sets the vocabulary consumed by common HIF and HTC code. Mailbox transports use fixed mailbox addresses and interrupt register structures. Pipe transports use the pipe-specific members in `ath6kl_hif_ops`. Scatter requests move through get, fill, submit, complete, and return-to-pool phases. Interrupt enable shadows are updated by common HIF code and written to target registers through the read/write operation.

## Dependencies

The header includes `common.h`, `core.h`, and Linux `scatterlist.h`. It depends on HTC constants such as `HTC_MAILBOX_NUM_MAX` and `struct htc_packet`, and on cfg80211 WOWLAN types for suspend operations.

## Integration Points

`hif.c` implements common routines declared here. `hif-ops.h` wraps the operation table. `htc_mbox.c` uses mailbox addresses, transfer flag combinations, interrupt controls, and scatter request definitions. `htc_pipe.c` uses the pipe operation members. Core setup stores the selected `ath6kl_hif_ops` in `struct ath6kl`.

## Risks

`hif.h` includes `core.h` while `core.h` includes `htc.h`, creating a tightly coupled header graph. Transfer flags are bitfields with no type safety; invalid combinations can reach bus implementations. Scatter limits are partly duplicated by ath6kl-specific defines, which can diverge. The flexible array in `hif_scatter_req` requires correct allocation sizing by HIF providers.

## Test and Build Signals

Build signals include all HIF implementations satisfying `struct ath6kl_hif_ops`. Runtime signals include correct mailbox block sizing, interrupt register reads/writes, scatter request pool behavior, BMI and diagnostic transfers, and pipe service mapping. Stress testing should include max scatter entries, max transfer size, RX buffer starvation, suspend/resume, and async completion ordering.
