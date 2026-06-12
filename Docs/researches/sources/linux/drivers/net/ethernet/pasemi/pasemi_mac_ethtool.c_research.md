# Research: sources/linux/drivers/net/ethernet/pasemi/pasemi_mac_ethtool.c

## Purpose
`pasemi_mac_ethtool.c` provides the PA Semi MAC driver's ethtool interface for message-level control, link reporting, ring occupancy reporting, hardware/RMON statistics, and PHY link setting passthrough.

## Important APIs/Data Structures
`ethtool_stats_keys[]` names one DMA drop counter plus 32 MAC RMON counters. `pasemi_mac_ethtool_get_msglevel()` and `pasemi_mac_ethtool_set_msglevel()` expose `mac->msg_enable`. `pasemi_mac_ethtool_get_ringparam()` reports maximum and current TX/RX ring occupancy using `TX_RING_SIZE`, `RX_RING_SIZE`, and `RING_USED()`. `pasemi_mac_get_sset_count()`, `pasemi_mac_get_ethtool_stats()`, and `pasemi_mac_get_strings()` implement the stats string/value contract. The exported `pasemi_mac_ethtool_ops` table is installed by the main driver.

## Control Flow
Ettool calls enter through `pasemi_mac_ethtool_ops`. Stats string queries copy the static key array. Stats value queries read RX interface drop state from `PAS_DMA_RXINT_RCMDSTA(mac->dma_if)` and then read 32 MAC RMON registers with `PAS_MAC_RMON(i)`. Link settings are delegated to PHY helpers, so PHY connection state from `pasemi_mac.c` determines whether those operations succeed.

## Dependencies
The file depends on Linux netdevice, ethtool, PCI headers, PA Semi DMA register helpers from `<asm/pasemi_dma.h>`, and the driver state/register definitions in `pasemi_mac.h`. It assumes `mac->tx` and `mac->rx` exist when ring parameters are requested.

## Integration Points
`pasemi_mac.c` declares the ops as `extern` and assigns them to `dev->ethtool_ops` during probe. Statistics integrate with ethtool `ETH_SS_STATS`, while link settings integrate with the PHY library via `phy_ethtool_get_link_ksettings` and `phy_ethtool_set_link_ksettings`.

## Risks
`get_ringparam` dereferences `mac->tx` and `mac->rx`; ethtool ring queries while the netdev is down may be unsafe if rings are allocated only during open. Stats ordering must remain exactly aligned between `ethtool_stats_keys[]` and `pasemi_mac_get_ethtool_stats()`. RMON counters are read directly without synchronization with reset/open code, so values can race with interface lifecycle.

## Test/Build Signals
Build signals include successful linkage of `pasemi_mac_ethtool_ops` with the main driver and availability of PA Semi register macros. Runtime checks should include `ethtool -S` returning 33 named counters, message level get/set persistence, link settings through PHY ethtool, and ring parameter reads while the interface is in supported states.
