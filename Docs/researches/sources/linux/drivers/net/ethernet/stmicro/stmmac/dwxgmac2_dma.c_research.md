# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwxgmac2_dma.c

## Purpose
This file implements DMA operations for XGMAC2. It resets and initializes the DMA core, configures AXI/sysbus behavior, programs channel descriptor base addresses and ring lengths, sets MTL RX/TX FIFO modes, handles DMA interrupts, probes hardware features, controls channel start/stop, and enables TSO, SPH, and TBS.

## Important APIs/Data Structures
- `dwxgmac210_dma_ops` is the exported DMA callback table.
- `struct stmmac_dma_cfg` supplies PBL, AAL, PBLx8, EAME, RX/TX PBL, and other DMA settings.
- `struct stmmac_axi` supplies AXI low-power, outstanding request limits, fixed-burst, and burst length settings.
- `struct dma_features` is populated from XGMAC hardware feature registers.

## Control Flow
- Reset sets `XGMAC_SWR` and polls for hardware to clear it.
- Channel initialization writes channel control, interrupt enable, per-channel PBL fields, and 64-bit descriptor base addresses.
- RX/TX mode functions compute FIFO queue sizes, thresholds, store-and-forward state, flow-control thresholds, and queue enable mode.
- DMA interrupt handling masks status by direction, updates error/normal IRQ counters, returns STMMAC handling flags, and clears enabled interrupt bits.
- Hardware feature probing reads feature registers 0 through 4 and converts encoded values into capability fields.

## Dependencies
- Includes `stmmac.h` and `dwxgmac2.h`.
- Uses `readl_poll_timeout`, `u32_replace_bits`, per-CPU stats, and 64-bit DMA address helpers.
- Called via callback macros from core STMMAC open, close, interrupt, ring, ethtool, and offload paths.

## Integration Points
- Selected by `hwif.c` for XGMAC and XLGMAC entries.
- Works with `dwxgmac2_descs.c` descriptor format and `dwxgmac2_core.c` MAC/MTL queue programming.
- Supplies `dma_cap` fields used by ethtool, FPE, EST, timestamp, queue count, and link capability logic.

## Risks
- Feature register decoding feeds many upper-layer decisions; off-by-one or wrong bit extraction can enable unsupported features.
- FIFO threshold programming depends on FIFO sizes and queue mode; AVB queues deliberately avoid RX flow control.
- Start/stop TX toggles both channel and global MAC TX enable, which can affect multi-channel behavior if callers do not coordinate.
- `dwxgmac_read_mmc_reg` style saturation is not here; DMA counters are separate, so interrupt counters must be protected correctly.

## Test/Build Signals
- Build should resolve the full `stmmac_dma_ops` table and XGMAC register macros.
- Runtime signals include DMA reset success, descriptor ring base programming, RX/TX traffic, interrupt accounting, TSO/SPH/TBS enabling, ethtool channel limits, and feature-dependent offloads.
