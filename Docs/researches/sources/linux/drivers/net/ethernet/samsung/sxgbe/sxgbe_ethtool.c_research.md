# Research: sources/linux/drivers/net/ethernet/samsung/sxgbe/sxgbe_ethtool.c

## Purpose
`sxgbe_ethtool.c` wires Samsung SXGBE private state and hardware controls into ethtool. It exposes driver info, message level, link, stats, channels, RX coalescing, RSS hash fields, register dumps, EEE settings, and PHY link settings.

## Important APIs/Data Structures
- `struct sxgbe_stats` maps ethtool stat names to size and byte offset in `struct sxgbe_priv_data`.
- `sxgbe_gstrings_stats[]` lists counters from `struct sxgbe_extra_stats`.
- `sxgbe_ethtool_ops` is the operation table assigned by `sxgbe_set_ethtool_ops()`.
- Coalescing conversion helpers `sxgbe_riwt2usec()` and `sxgbe_usec2riwt()` translate between hardware RIWT units and microseconds using `sxgbe_clk`.

## Control Flow
Stats string and count callbacks expose `SXGBE_STATS_LEN`. Stats retrieval optionally queries PHY EEE wake errors, then walks the stats table, reads each field from `priv` by offset, and emits it as a `u64`. Channel reporting returns max RX/TX channels and current queue constants.

EEE get/set checks hardware capability, delegates to PHY ethtool helpers, disables EEE through `sxgbe_disable_eee_mode()` when requested, or revalidates through `sxgbe_eee_init()` before accepting a new TX LPI timer. Coalescing get/set converts RX usecs to/from RIWT, validates range and `use_riwt`, stores `priv->rx_riwt`, and calls `priv->hw->dma->rx_watchdog()`.

RSS field getters report supported default hash fields for IPv4/IPv6 flow types. Setters reject unsupported hash bits, require ports for TCP/UDP, reject ports for pure IP/AH/ESP/SCTP classes, OR the relevant RSS control bits into the RSS control register, and read back for posting. Register dump walks MAC, MTL, and DMA register ranges into a fixed `REG_SPACE_SIZE` buffer.

## Dependencies
The file depends on clock, interrupt, netdevice, net timestamp, PHY, and PTP headers, plus local `sxgbe_common.h`, `sxgbe_reg.h`, and `sxgbe_dma.h`. It uses PHY ethtool helpers, EEE helpers implemented elsewhere, and DMA ops from `priv->hw`.

## Integration Points
`sxgbe_set_ethtool_ops()` is called by main driver setup to attach this table to a netdev. The callbacks integrate with PHY state (`dev->phydev`), private statistics filled by descriptor/DMA/core paths, DMA RX watchdog programming, MMIO register dumps, and EEE state from the main driver.

## Risks
`sxgbe_get_ethtool_stats()` chooses between `u64` and `u32` reads but `struct sxgbe_extra_stats` fields are `unsigned long`; on 64-bit platforms this is not `u32`, so the fallback can truncate if `sizeof(unsigned long)` differs from both checked assumptions. RSS setters OR new mode bits into the existing register without clearing previous mode bits. Register dump uses `BUG_ON()` if ranges exceed `REG_SPACE_SIZE`, which is harsh for a diagnostic path. Coalescing rejects zero usecs and depends on a valid nonzero clock rate. EEE set updates `priv->eee_enabled` before all validation completes.

## Test/Build Signals
Build signals include ethtool API signature compatibility, especially `ethtool_keee`, coalesce, and RSS field callbacks. Runtime validation includes `ethtool -i`, stats strings/counts, `ethtool -S`, channel reporting, RX coalescing range checks, RSS field get/set behavior, register dump length/content, EEE get/set with PHY support, and link settings delegated to PHY.
