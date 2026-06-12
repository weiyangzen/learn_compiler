# Research: sources/linux/drivers/net/ethernet/mediatek/mtk_star_emac.c

## Purpose

`mtk_star_emac.c` is a standalone platform Ethernet MAC driver for MediaTek STAR EMAC IP used on MT85xx/MT8175/MT8365-class SoCs. It manages MMIO registers through regmap, descriptor rings, DMA mapping, NAPI TX/RX, MDIO/PHY connection, multicast filtering, statistics, suspend/resume, and SoC-specific MII/RMII interface configuration.

## Important APIs/Data Structures

- Register macros define PHY control, MAC config, flow control, hash table, TX/RX DMA control, descriptor base pointers, interrupts, counters, syscon interface selection, and clock delay/inversion bits.
- `struct mtk_star_ring_desc` is the DMA descriptor format with status, data pointer, VLAN tag, and reserved word.
- `struct mtk_star_ring` stores descriptor base, per-descriptor skb and DMA address arrays, and head/tail indexes.
- `struct mtk_star_priv` is per-netdev state: regmaps, clocks, coherent ring memory, TX/RX rings, MDIO bus, NAPI objects, PHY state, timing flags, compatibility data, spinlock, and stats.
- `struct mtk_star_compat` provides per-compatible interface programming and clock divider values.
- Driver entry points are `mtk_star_probe()`, netdev ops, ethtool ops, PM ops, and the platform driver declaration.

## Control Flow

Probe allocates an Ethernet netdev, maps registers, obtains PERICFG syscon, IRQ, clocks, phy mode and phy handle, configures interface/timing, sets a 32-bit DMA mask, allocates coherent descriptor memory, initializes MDIO, chooses a MAC address, adds RX/TX NAPI, marks PHY PM handling, and registers the netdev.

Open calls `mtk_star_enable()`: it disables power-down, masks interrupts, stops DMA, programs MAC address/config, resets the hash table, initializes descriptors and RX SKBs, requests the IRQ, enables NAPI and interrupts, connects/starts PHY, starts DMA, and wakes the queue. TX maps the skb head, pushes one TX descriptor, accounts the queue, stops the queue if ring space is low, and resumes TX DMA. TX NAPI reclaims completed descriptors and wakes the queue. RX NAPI pops completed RX descriptors, drops/reuses error packets, allocates replacement SKBs, unmaps and submits received packets, then reposts descriptors and resumes RX DMA.

Stop disables queue/NAPI/interrupts/DMA, stops and disconnects PHY, frees IRQ, and releases mapped RX/TX SKBs. The IRQ handler acknowledges status, masks RX/TX completion interrupts before scheduling NAPI, and rolls hardware counters on threshold interrupts. Suspend/resume wrap disable/enable around clock gating.

## Dependencies

The driver depends on kernel netdevice, PHYLIB/MDIO, of_mdio/of_net, DMA mapping, platform device, regmap MMIO, syscon, clocks, NAPI, and PM helpers. It is independent from the main `mtk_eth.o` PPE/WED driver in this work item.

## Integration Points

- Device tree compatibles select either MT8516-style or MT8365-style interface setup through `mtk_star_of_match`.
- PERICFG syscon registers configure MII/RMII mode and RMII clock direction.
- `of_phy_connect()` binds the netdev to the PHY node, while the driver's MDIO bus exposes child PHYs.
- Kconfig builds this as `mtk_star_emac.o` under `CONFIG_NET_MEDIATEK_STAR_EMAC`.

## Risks

- TX currently maps only `skb_headlen()` but uses `skb->len` in descriptor length/accounting; fragmented SKBs would be unsafe unless upper layers prevent them.
- RX and TX descriptor ownership depends on `dma_rmb()`/`dma_wmb()` ordering around `MTK_STAR_DESC_BIT_COWN`.
- RX DMA mapping intentionally uses `skb_tail_pointer(skb) - 2` for `4N + 2` alignment; changing skb reservations can break alignment.
- `mtk_star_rx()` returns `-1` when no descriptor is available; `napi_complete_done()` receives that value if `work_done < budget`, which is a delicate convention.
- Hash table programming has polling timeouts and BIST status checks; multicast filter failures degrade receive filtering.

## Test/Build Signals

- Built with `CONFIG_NET_MEDIATEK_STAR_EMAC`, which selects `PHYLIB` and `REGMAP_MMIO`.
- Device tree probe requires a supported compatible, `mediatek,pericfg`, `phy-handle`, clocks named `core`, `reg`, `trans`, and an IRQ.
- Runtime validation should include open/stop, DHCP/ping traffic, multicast/promiscuous/allmulti toggles, ethtool link settings, MDIO reads/writes, suspend/resume, and counter rollover.
- Build warnings around skb fragmentation, DMA address width, or regmap access would be significant.
