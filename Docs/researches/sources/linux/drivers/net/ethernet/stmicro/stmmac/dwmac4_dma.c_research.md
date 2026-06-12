# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac4_dma.c

## Purpose
This file implements DMA operations for DWMAC4 and DWMAC410-class cores. It configures system bus and AXI behavior, per-channel control, descriptor base addresses, ring lengths and tail pointers via lib helpers, MTL RX/TX operation modes, FIFO sizing, flow-control thresholds, hardware feature decoding, TSO, queue mode, split header, and TBS enablement.

## Important APIs/Data Structures
The exported operation tables are `dwmac4_dma_ops` and `dwmac410_dma_ops`. Key helpers include `dwmac4_dma_axi()`, channel init functions, `dwmac4_dma_init()`, `_dwmac4_dump_dma_regs()`, RX/TX operation-mode functions, `dwmac4_get_hw_feature()`, `dwmac4_enable_tso()`, `dwmac4_qmode()`, `dwmac4_set_bfsize()`, `dwmac4_enable_sph()`, and `dwmac4_enable_tbs()`. It uses `struct stmmac_dma_cfg`, `struct stmmac_axi`, `struct dma_features`, and optional `struct dwmac4_addrs`.

## Control Flow
Global DMA init programs system bus options, EAME, MSI interrupt mode, and descriptor cache host enable. Channel init programs PBL, interrupt masks, descriptor bases, and optional upper address words. Operation-mode callbacks program MTL store-and-forward or threshold modes, queue enablement, FIFO sizes, and RX flow-control thresholds. Feature decoding reads four GMAC hardware feature registers and translates them into stmmac capability fields.

## Dependencies
The file depends on `dwmac4.h`, `dwmac4_dma.h`, `stmmac.h`, Linux MMIO and bitfield helpers, and `dwmac4_lib.c` for reset/start/stop/interrupt/tail/ring helpers referenced in the ops tables.

## Integration Points
The stmmac core uses these tables for DWMAC4-class DMA setup, feature discovery, RX/TX queue activation, descriptor ring programming, interrupt handling, TSO enablement, split-header operation, and TBS on DWMAC410.

## Risks
Feature decoding controls advertised capabilities; incorrect bit handling can expose unsupported offloads. FIFO calculations assume byte sizes divisible into 256-byte units. RX flow control is disabled for AVB queues and tuned by FIFO size; queue misclassification can affect pause behavior. TBS enablement verifies the bit after write and can fail with `-EIO`.

## Test/Build Signals
Build signal is successful DWMAC4 DMA compilation and linkage with `dwmac4_lib.c`. Runtime signals include DMA reset, descriptor base high/low programming on 64-bit DMA systems, queue TX/RX under traffic, feature reports matching hardware, TSO and SPH operation, RX watchdog writes, TBS enablement on capable cores, and valid ethtool register dumps.
