# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/common.h

## Purpose
This header defines common STMMAC constants, hardware capability fields, statistics structures, MAC/descriptor mode contracts, PHY interface encodings, buffer sizes, and cross-core setup prototypes.

## Important APIs/Data Structures
Important structures include `struct stmmac_extra_stats`, `struct stmmac_safety_stats`, `struct dma_features`, `struct mac_link`, `struct mii_regs`, `struct mac_device_info`, and `struct stmmac_rx_routing`. It also defines per-queue and per-CPU statistics containers using `u64_stats_t`.

Key constants include Synopsys core version IDs, DMA ring size bounds, flow-control modes, DMA hardware feature bits, PHY interface select encodings, MSI vector limits, interrupt status enums, EEE/FPE bits, buffer sizes, chain/ring mode IDs, RSS/VLAN constants, and common MAC control bits. It declares setup functions for DWMAC100/1000/4, XGMAC2, XLGMAC2, MAC address helpers, MAC enable helpers, and TX FIFO flush.

## Control Flow
The only executable code is the inline `dwmac_is_xmac`, which classifies GMAC4/XGMAC style cores. Otherwise, this file is a shared contract consumed by core implementation files and glue drivers.

## Dependencies
The header includes netdevice, PHY, STMMAC platform data, XPCS, module support, descriptor definitions, hardware interface declarations, and MMC definitions. VLAN support conditionally includes 802.1Q headers.

## Integration Points
Every STMMAC core and glue driver uses this file to agree on feature bits, queue counts, descriptor mode IDs, MAC capability tables, and setup function declarations. The listed Intel, i.MX, Ingenic, DWC QoS, and generic glue files depend on constants from here.

## Risks
This is a broad internal ABI. Changing enum values, capability fields, buffer sizes, or `mac_device_info` members can break multiple core files and out-of-tree glue. `STMMAC_NEXT_ENTRY` assumes power-of-two ring sizes. Feature bit names map to hardware registers, so wrong masks corrupt capability detection. Statistics layout affects ethtool presentation.

## Test/Build Signals
Build signals come from nearly all `CONFIG_STMMAC_ETH` combinations. Runtime validation should include capability parsing, queue count bounds, ring-size power-of-two behavior, MSI vector assignment, flow-control modes, EEE/LPI events, VLAN operations, and each core setup path declared here.
