# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac1000_dma.c

## Purpose
This file implements stmmac DMA operations for DWMAC1000/GMAC cores. It configures AXI bus behavior, DMA channel bus modes, descriptor base addresses, RX/TX threshold or store-and-forward modes, RX FIFO flow-control thresholds, register dumps, hardware feature decoding, and RX interrupt watchdog programming.

## Important APIs/Data Structures
`dwmac1000_dma_ops` is the exported `struct stmmac_dma_ops` table. Key helpers include `dwmac1000_dma_axi()`, `dwmac1000_dma_init_channel()`, `dwmac1000_dma_operation_mode_rx()`, `dwmac1000_dma_operation_mode_tx()`, `dwmac1000_get_hw_feature()`, and `dwmac1000_rx_watchdog()`. The operations use `struct stmmac_dma_cfg`, `struct stmmac_axi`, and `struct dma_features`.

## Control Flow
DMA init programs PBL, separate TX/RX PBL, fixed/mixed bursts, ATDS, AAL, and interrupt masks. RX/TX channel init writes descriptor ring base addresses. AXI setup modifies LPI, outstanding limits, and burst length selection. RX mode toggles store-and-forward, receive thresholds, and FIFO flow-control thresholds based on FIFO size. TX mode toggles store-and-forward, OSF, and transmit thresholds. Feature decoding reads `DMA_HW_FEATURE` and fills stmmac capabilities, returning `-EOPNOTSUPP` for old hardware with no feature register.

## Dependencies
The file depends on `dwmac1000.h` for GMAC DMA masks and on `dwmac_dma.h`/`dwmac_lib.c` for shared reset, start/stop, interrupt, and DMA poll helpers. Linux MMIO and bitfield helpers provide register access and field replacement.

## Integration Points
The stmmac core calls this table after GMAC setup to initialize DMA rings, handle interrupts, expose hardware capabilities, and tune DMA modes from platform settings and ethtool/NAPI behavior. `EXPORT_SYMBOL_GPL(dwmac1000_dma_ops)` allows use from other stmmac objects.

## Risks
Hardware feature decoding is single-register and older hardware can report zero, requiring fallback capabilities elsewhere. FIFO flow-control thresholds assume at least 4 KiB RX FIFO for enabling flow control. PBL and burst settings interact with platform bus constraints; invalid DT `stmmac-axi-config` values can reduce throughput or cause bus faults.

## Test/Build Signals
Build signal is successful compilation and symbol resolution for `dwmac1000_dma_ops`. Runtime signals include DMA reset success, RX/TX descriptors consumed from programmed bases, interrupt handling through shared `dwmac_dma_interrupt`, correct feature reporting in logs/ethtool, RX watchdog operation, and stable traffic under store-and-forward and threshold modes.
