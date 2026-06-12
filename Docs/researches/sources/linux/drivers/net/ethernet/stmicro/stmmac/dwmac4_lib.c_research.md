# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac4_lib.c

## Purpose
This file provides shared low-level DWMAC4 DMA and MAC helper functions used by DWMAC4-class DMA operation tables. It handles software reset, ring tail pointers, DMA start/stop, ring lengths, interrupt enable/disable, DMA interrupt status decoding, DWMAC4 MAC address writes, and MAC RX/TX enablement.

## Important APIs/Data Structures
Public helpers include `dwmac4_dma_reset()`, `dwmac4_set_rx_tail_ptr()`, `dwmac4_set_tx_tail_ptr()`, `dwmac4_dma_start_tx()`, `dwmac4_dma_stop_tx()`, `dwmac4_dma_start_rx()`, `dwmac4_dma_stop_rx()`, `dwmac4_set_tx_ring_len()`, `dwmac4_set_rx_ring_len()`, `dwmac4_enable_dma_irq()`, `dwmac4_disable_dma_irq()`, `dwmac4_dma_interrupt()`, `stmmac_dwmac4_set_mac_addr()`, and `stmmac_dwmac4_set_mac()`.

## Control Flow
Reset sets `DMA_BUS_MODE_SFT_RESET` and polls for completion. Start helpers set DMA channel start bits and also enable GMAC TX/RX in `GMAC_CONFIG`. Stop helpers clear channel start bits. IRQ helpers toggle RX/TX interrupt enables. The interrupt handler masks by RX/TX direction, updates abnormal and normal interrupt counters, returns stmmac action flags, and clears only enabled status bits. MAC address helper writes high/low words with address enable and channel select.

## Dependencies
The file depends on `common.h`, `dwmac4_dma.h`, `dwmac4.h`, `stmmac.h`, Linux MMIO, polling, and delay helpers. It relies on platform `dwmac4_addrs` for register addressing.

## Integration Points
`dwmac4_dma.c` references these helpers in `dwmac4_dma_ops` and `dwmac410_dma_ops`. `dwmac4_core.c` uses the DWMAC4-specific MAC enable/address helpers for newer operation tables. Stmmac NAPI and IRQ paths consume the interrupt return flags.

## Risks
Clearing status as `intr_status & intr_en` means disabled pending bits can remain latched; changing this affects interrupt behavior. Start TX/RX also changes MAC enable bits, so sequencing with MAC core callbacks matters. Address writes set DCS to channel 0, which is appropriate for current use but relevant if channel-specific address filtering changes.

## Test/Build Signals
Build signals are successful linkage with DWMAC4 DMA ops. Runtime signals include DMA reset poll success, tail pointer updates causing descriptor consumption, RX/TX start/stop behavior, interrupt counters and action flags under traffic/error injection, MAC enable/disable effects, and correct programmed MAC addresses.
