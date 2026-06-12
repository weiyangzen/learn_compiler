# Research: sources/linux/drivers/net/ethernet/samsung/sxgbe/sxgbe_dma.h

## Purpose
`sxgbe_dma.h` declares DMA configuration constants and the DMA operation table for the Samsung SXGBE driver.

## Important APIs/Data Structures
- `SXGBE_DMA_BLENMAP_LSHIFT`, `SXGBE_DMA_TXPBL_LSHIFT`, and `SXGBE_DMA_RXPBL_LSHIFT` define register shift positions for burst-length and PBL programming.
- `DEFAULT_DMA_PBL` is the default programmable burst length.
- `struct sxgbe_dma_ops` declares callbacks for DMA init, channel init, DMA TX kick, IRQ enable/disable, TX/RX start/stop, per-channel TX stop/start, interrupt status decoding, RX watchdog programming, and TSO enable.
- `sxgbe_get_dma_ops()` returns the implementation table from `sxgbe_dma.c`.

## Control Flow
The header has no executable flow. It defines the callback contract that higher-level driver code uses to sequence DMA setup, runtime queue control, interrupt handling, and offload configuration.

## Dependencies
It forward-declares `struct sxgbe_extra_stats` and uses `dma_addr_t`/`void __iomem` types from kernel headers included by users. It is paired with `sxgbe_common.h` and `sxgbe_dma.c`.

## Integration Points
`struct sxgbe_ops` in `sxgbe_common.h` stores a pointer to this operation table. `sxgbe_dma.c` implements it, and main driver/ethtool paths call through it for hardware DMA behavior.

## Risks
The include guard closing comment says `__SXGBE_CORE_H__`, which is stale but harmless. Since the API accepts raw channel counts and channel numbers, callers must validate bounds. Register shift constants must stay synchronized with `sxgbe_reg.h` and the hardware manual.

## Test/Build Signals
Build signals include matching function pointer signatures between `sxgbe_dma.h` and `sxgbe_dma.c`. Runtime signals include successful channel initialization, interrupt handling, queue start/stop, RX coalescing changes, and TSO enablement.
