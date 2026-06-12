# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac4.h

## Purpose
This header is the central DWMAC4/5 MAC and MTL register definition file. It defines GMAC4 register offsets, packet filter bits, queue routing and priority fields, EEE/PMT/PCS/PTP bits, hardware feature fields, MTL scheduler and queue register helpers, debug bits, and exported DMA operation table declarations.

## Important APIs/Data Structures
Important definitions include `GMAC_CONFIG`, `GMAC_PACKET_FILTER`, `GMAC_RXQ_CTRL*`, `GMAC_HW_FEATURE*`, address helpers, L3/L4 filter registers, timestamp fields, MTL operation and per-queue helper functions, CBS/ETS register helpers, debug bit fields, `GMAC_CORE_INIT`, and `GMAC_REG_NUM`. It declares `dwmac4_dma_ops` and `dwmac410_dma_ops`.

## Control Flow
The file has no executable control flow except inline address calculators. Those helpers apply optional `struct dwmac4_addrs` offsets to MTL register base calculations, allowing platforms with shifted queue register layouts to reuse the same core logic.

## Dependencies
It depends on Linux bitfield macros and local stmmac structures that define `struct dwmac4_addrs`. It is included by DWMAC4 core, DMA, lib, DWMAC5, and some platform glue.

## Integration Points
`dwmac4_core.c` uses MAC, queue, filter, PCS, EEE, and debug fields. `dwmac4_dma.c` and `dwmac4_lib.c` use MTL and MAC enable bits. `dwmac5.c` builds on DWMAC4 MTL/GMAC definitions for RX parser and PPS features.

## Risks
This header is shared by multiple generations, so changing a register definition can affect DWMAC4, DWMAC410, DWMAC510, and DWMAC5 features. Queue helper offsets must remain consistent with platform `dwmac4_addrs`; mismatches will target wrong MTL channels. Hardware feature fields feed capability detection and netdev feature exposure.

## Test/Build Signals
Build signals are successful compilation of all DWMAC4/5 users. Runtime signals include correct queue routing, MTL scheduler programming, multicast/unicast filtering, EEE interrupts, PCS status, debug stats, and hardware feature reporting across DWMAC4 and DWMAC5-class devices.
