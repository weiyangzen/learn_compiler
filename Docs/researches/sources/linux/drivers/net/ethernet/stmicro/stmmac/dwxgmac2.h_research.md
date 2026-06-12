# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwxgmac2.h

## Purpose
This header is the register and descriptor contract for Synopsys DesignWare XGMAC2 support in the STMMAC driver. It names MAC, MTL, DMA, timestamp, RSS, L3/L4 filter, safety, FPE-related interrupt, and descriptor bitfields used by the XGMAC core, descriptor, DMA, MMC, FPE, ethtool, and hardware interface implementations.

## Important APIs/Data Structures
- `XGMAC_*` register offsets cover MAC configuration, packet filters, hash tables, queue routing, interrupt enables/status, PMT, LPI, hardware feature registers, MDIO, MAC addresses, RSS, timestamp/PPS, MTL queues, DMA channels, TBS, and safety interrupts.
- Descriptor bitfields define XGMAC TX/RX ownership, first/last descriptor markers, checksum insertion, TSO, VLAN insertion, timestamp context, receive status, RSS hash status, and time-based scheduling fields.
- Export declarations expose `dwxgmac210_ops`, `dwxlgmac2_ops`, `dwxgmac210_dma_ops`, and `dwxgmac210_desc_ops` to the STMMAC hardware selection layer.

## Control Flow
This file has no executable control flow. Its constants are consumed by functions that perform read-modify-write register programming, poll busy bits, decode descriptor status, and populate operation tables.

## Dependencies
- Includes `common.h` for shared STMMAC constants such as DMA AXI fields and LPI status bits.
- Requires Linux bit macros such as `BIT`, `GENMASK`, and `FIELD_PREP` through included kernel headers.
- The operation table externs depend on `struct stmmac_ops`, `struct stmmac_dma_ops`, and `struct stmmac_desc_ops` declarations from the surrounding driver headers.

## Integration Points
- `dwxgmac2_core.c` uses the MAC/MTL/RSS/filter/timestamp/safety definitions.
- `dwxgmac2_dma.c` uses DMA channel, feature, FIFO, interrupt, and TBS definitions.
- `dwxgmac2_descs.c` uses descriptor fields for ownership, status, VLAN, checksum, TSO, RSS, and TBS.
- `stmmac_fpe.c`, `mmc_core.c`, `stmmac_ethtool.c`, and `hwif.c` use exported offsets or operation symbols.

## Risks
- Register bit masks are hardware ABI: an incorrect offset or mask can silently corrupt unrelated hardware configuration.
- Some masks overlap intentionally between descriptor context and normal formats, so users must apply them only in the correct descriptor format.
- `XMGAC_L3_ADDR3` appears misspelled relative to `XGMAC_*`, which can cause lookup surprises even if unused.
- Queue-indexed macros assume callers stay within supported queue/channel counts.

## Test/Build Signals
- Compile coverage comes from STMMAC XGMAC-enabled builds that include `dwxgmac2_core.c`, `dwxgmac2_dma.c`, and `dwxgmac2_descs.c`.
- Runtime signals include successful feature probing, queue setup, RSS/filter programming, descriptor TX/RX, PTP, FPE, and ethtool register dumps on XGMAC hardware.
- Static build failures are likely if field names drift from the code using these macros.
