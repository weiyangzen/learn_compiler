# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac_lib.c

## Purpose
This file implements shared helper functions for older DWMAC DMA cores and common MAC address/MAC enable helpers. It is used by DWMAC100 and DWMAC1000 operation tables for reset, poll demand, interrupt masking, DMA start/stop, interrupt decoding, TX FIFO flushing, and MAC address access.

## Important APIs/Data Structures
Public functions include `dwmac_dma_reset()`, `dwmac_enable_dma_transmission()`, `dwmac_enable_dma_reception()`, `dwmac_enable_dma_irq()`, `dwmac_disable_dma_irq()`, `dwmac_dma_start_tx()`, `dwmac_dma_stop_tx()`, `dwmac_dma_start_rx()`, `dwmac_dma_stop_rx()`, `dwmac_dma_interrupt()`, `dwmac_dma_flush_tx_fifo()`, `stmmac_set_mac_addr()`, `stmmac_set_mac()`, and `stmmac_get_mac_addr()`. MAC address helpers are exported for other stmmac modules.

## Control Flow
Reset sets the DMA software-reset bit and polls until clear. Poll-demand helpers write to TX/RX demand registers. IRQ helpers toggle RX/TX interrupt bits. Start/stop helpers set or clear TX/RX DMA control bits. The interrupt handler reads channel status, direction-filters it, updates per-CPU and extra stats, returns stmmac action flags for RX/TX handling or hard errors, warns on unexpected optional block interrupts, and clears handled status bits. MAC helpers write/read high and low address words and toggle generic MAC RX/TX enable bits.

## Dependencies
The file depends on `common.h`, `dwmac_dma.h`, `stmmac.h`, Linux MMIO, and polling helpers. It uses stmmac stats structures and interrupt action constants.

## Integration Points
`dwmac100_dma_ops` and `dwmac1000_dma_ops` reference these helpers directly. `dwmac100_core.c`, `dwmac1000_core.c`, and sun8i code use `stmmac_set_mac_addr()` and `stmmac_get_mac_addr()`. The stmmac IRQ path consumes the action flags returned by `dwmac_dma_interrupt()`.

## Risks
The interrupt handler reads `DMA_INTR_ENA` without channel offset in one RX check, matching existing legacy behavior but worth preserving carefully. Status clearing writes only low handled bits; changing it can alter interrupt latching. `dwmac_dma_flush_tx_fifo()` busy-waits without an explicit timeout and should only run when hardware is expected to complete.

## Test/Build Signals
Build signal is successful linkage for DWMAC100/1000 users and exported MAC helpers. Runtime signals include reset completion, RX/TX poll-demand effectiveness, correct interrupt counters/actions under traffic and error cases, TX FIFO flush completion, and correct MAC address reads/writes.
