# Research: sources/linux/drivers/net/ethernet/altera/altera_sgdma.c

## Purpose
`altera_sgdma.c` implements the legacy SGDMA backend for the Altera Triple-Speed Ethernet driver. It maps descriptor memory for DMA, builds two-descriptor chains, starts asynchronous TX/RX DMA operations, tracks pending buffers in lists, and reports TX/RX completions.

## Important APIs and Data Structures
The file implements the interface declared in `altera_sgdma.h`: initialize/uninitialize, reset, IRQ clear and placeholder enable/disable functions, TX buffer submission, TX completion query, RX start, RX descriptor add, and RX status.

It uses `struct sgdma_descrip` and `struct sgdma_csr` from `altera_sgdmahw.h`, plus `struct altera_tse_private` and `struct tse_buffer` from the main driver. Pending TX and RX buffers are tracked on `priv->txlisthd` and `priv->rxlisthd`.

## Control Flow
Initialization sets TX/RX control defaults, initializes pending lists, maps TX and RX descriptor MMIO-backed memory for DMA, zeroes descriptor memory, and syncs it for device access. Uninitialize unmaps descriptor memory if mapped.

Reset zeroes descriptor memory and toggles SGDMA software reset for TX and RX CSRs. IRQ enable/disable functions are no-ops because SGDMA interrupts remain enabled after initial setup, while clear functions set `SGDMA_CTRLREG_CLRINT`.

TX submission checks whether TX SGDMA is busy, fills descriptor 0 and next descriptor 1 for a fixed-write transmit, starts async write, and queues the buffer on the pending TX list. TX completion reports one ready buffer when hardware is idle, descriptor ownership has returned to software, and a queued TX buffer can be dequeued.

RX submission queues buffers only; `sgdma_start_rxdma()` or RX status recovery calls `sgdma_async_read()`, which peeks the RX list head, programs descriptor 0 to write into the buffer DMA address until EOP, syncs the descriptor, writes the next descriptor pointer, and starts RX DMA. RX status checks CSR EOP, syncs descriptor for CPU, packs descriptor status and bytes transferred into a 32-bit return value, dequeues the RX buffer when a status is present, clears CSR state, and restarts RX.

## Dependencies
The file depends on list handling, MMIO utility helpers from `altera_utils.h`, main TSE private structures from `altera_tse.h`, DMA mapping/sync APIs, udelay polling, and SGDMA hardware definitions.

## Integration Points
The main Altera TSE driver supplies descriptor memory windows, bus addresses, CSR bases, buffer lists, locks, and RX/TX buffer objects. It calls this backend through the same conceptual operation surface as mSGDMA.

## Risks
The code maps descriptor memory by casting `__iomem` pointers to CPU pointers for DMA mapping, which is hardware/platform-sensitive. TX waits up to about 100 microseconds for busy to clear and returns no submission on timeout. RX restart depends on a queued buffer being available; otherwise it logs an error and returns no work. List operations assume the caller holds the correct mutual exclusion, as noted in comments but not enforced in this file.

## Test and Build Signals
Build signals include successful compilation into the composite Altera TSE object. Runtime signals include successful descriptor DMA mapping, no TX busy timeouts, TX completion dequeuing exactly submitted buffers, RX EOP status producing valid length/status, RX restarts after completion, and clean unmap during device teardown.
