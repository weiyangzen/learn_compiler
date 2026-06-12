# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac100.h

## Purpose
This header defines the DWMAC100 register map and bit fields used by the 10/100 MAC core and DMA support. It is the local hardware contract for `dwmac100_core.c` and `dwmac100_dma.c`.

## Important APIs/Data Structures
The header provides MAC register offsets such as `MAC_CONTROL`, address registers, hash table registers, MII access registers, flow control, VLAN tag registers, and DMA-related bit masks used by the DWMAC100 path. It defines `MAC_CORE_INIT`, MAC control bits for speed, duplex, filtering, and loopback, `MAC_FLOW_CTRL_PT_MASK`, `MAC_FLOW_CTRL_ENABLE`, `DMA_BUS_MODE_PBL_MASK`, `DMA_BUS_MODE_DEFAULT`, transmit threshold values in `enum ttc_control`, and missed-frame counter masks.

## Control Flow
The header has no executable flow. Its constants drive read/modify/write sequences in the DWMAC100 core setup, filtering, flow-control, loopback, DMA bus-mode setup, DMA operation-mode selection, register dumps, and missed-frame diagnostics.

## Dependencies
It includes `<linux/phy.h>` and local `common.h`, so users get PHY definitions and shared stmmac constants such as hash sizing and generic MAC-control naming. It depends on Linux bit macros like `GENMASK`.

## Integration Points
`dwmac100_setup()` consumes the MII register and mask definitions to configure `mac_device_info`. `dwmac100_ops` uses MAC control and hash constants for netdevice mode changes. `dwmac100_dma_ops` uses DMA bus and missed-frame masks for initialization and statistics.

## Risks
Any offset or mask change directly affects MMIO writes on DWMAC100 hardware. The header uses older DMA CSR naming shared with `dwmac_dma.h`; mixing DWMAC100 and newer DWMAC4 register definitions would corrupt unrelated registers. The missed-frame masks are used for counter overflow accounting, so bit mistakes can skew statistics.

## Test/Build Signals
Build signals are successful compilation of `dwmac100_core.c` and `dwmac100_dma.c`. Runtime signals include correct MAC address programming, multicast hash filtering, flow control writes, DMA PBL programming, transmit threshold changes, and missed-frame ethtool statistics on DWMAC100 hardware.
