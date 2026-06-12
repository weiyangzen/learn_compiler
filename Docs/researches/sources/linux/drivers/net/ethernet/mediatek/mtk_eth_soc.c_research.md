# Research: sources/linux/drivers/net/ethernet/mediatek/mtk_eth_soc.c

## Purpose

`mtk_eth_soc.c` is the main MediaTek SoC Ethernet platform driver. It probes SoC-specific Ethernet frame-engine hardware from device tree, initializes clocks, syscon/regmap resources, MDIO, SGMII PCS, DMA rings, NAPI, phylink-backed netdevs, PPE offload, WED hooks, XDP/page-pool support, ethtool operations, reset recovery, and per-SoC register maps.

## Important APIs/Data Structures

- Module parameter `msg_level` controls default netif logging verbosity.
- `mtk_reg_map`, `mt7628_reg_map`, `mt7986_reg_map`, and `mt7988_reg_map` map logical PDMA/QDMA/PPE/WDMA/GDM/PSE registers to offsets for different SoC generations.
- `mtk_ethtool_stats[]` maps `struct mtk_hw_stats` fields, including XDP counters, into ethtool string/stat offsets.
- `mtk_clks_source_name[]` lists clock names consumed during probe.
- MMIO helpers `mtk_w32()`, `mtk_r32()`, and `mtk_m32()` are the local register access API used throughout this file and by the path helper.
- MDIO helpers implement C22 and C45 reads/writes through the `MTK_PHY_IAC` access register and back a `mii_bus`.
- `mtk_phylink_ops` and `rt5350_phylink_ops` define MAC callbacks for normal MediaTek GMAC/XGMAC hardware and the limited MT7628/RT5350 path.
- Netdev operations are collected in `mtk_netdev_ops`; ethtool operations are collected in `mtk_ethtool_ops`.
- DMA state is organized through `mtk_tx_ring`, `mtk_rx_ring`, `mtk_tx_buf`, hardware TX/RX descriptor formats, page pools, scratch/FQ DMA memory, and optional SRAM allocation.
- The bottom SoC tables, such as `mt2701_data`, `mt7621_data`, `mt7986_data`, `mt7988_data`, and `rt5350_data`, define capabilities, feature flags, required clocks, descriptor sizes, DMA limits, PPE parameters, and RX IRQ masks.
- `of_mtk_match[]` maps compatible strings to the SoC tables, and `mtk_driver` registers the platform driver.

## Control Flow

Probe allocates `struct mtk_eth`, binds SoC data from the OF match table, maps the frame-engine MMIO region, configures DMA masks for 36-bit DMA SoCs, initializes locks/work items/DIM state, resolves `ethsys`, `infra`, optional coherency, SGMII PCS, pinctrl, SRAM, WED phandles, IRQs, and clocks. It then initializes hardware, discovers child `mediatek,eth-mac` nodes, creates each netdev with phylink and feature flags, requests IRQs, initializes MDIO where applicable, creates PPE/offload instances, registers netdevs, adds a dummy NAPI netdev, stores driver data, and starts reset monitoring.

Open connects phylink, starts shared DMA only for the first active netdev, starts PPE engines, configures GDM forwarding to PDMA/PPE, updates PPE MTU, enables NAPI and interrupts, starts phylink, and starts TX queues. Stop reverses that per netdev and tears down shared DMA only when the shared reference count reaches zero. Remove stops all devices, exits WED, deinitializes hardware, removes NAPI, unregisters/frees netdevs, destroys SGMII PCS, and cleans MDIO.

TX flow enters through `mtk_start_xmit()`, validates reset/ring space, handles VLAN/GSO details, maps SKB data and fragments in `mtk_tx_map()`, writes v1/v2 descriptors, advances the QDMA/PDMA context pointer, and accounts completions in TX NAPI via `mtk_poll_tx_qdma()` or `mtk_poll_tx_pdma()`. RX flow uses RX NAPI, reads completed descriptors in `mtk_poll_rx()`, identifies the source MAC, swaps in a fresh buffer, optionally runs XDP, builds an SKB, applies checksum/hash/DSA/PPE metadata, submits to GRO, and returns descriptors to hardware.

Reset control is handled by timeout checks, DMA hang monitoring, `mtk_pending_work()`, warm/full hardware reset helpers, and a stop/reopen cycle under RTNL. Phylink callbacks configure mux paths, SGMII/PCS selection, MAC mode, link-up/down registers, pause, EEE, and queue speed shaping.

## Dependencies

The file depends on Linux platform device, OF, syscon/regmap, clocks, reset, pinctrl, runtime PM, phylink, LynxI PCS, MDIO, netdev, NAPI, DSA, page pool, XDP/BPF, DMA mapping, generic allocator, DIMLIB, ethtool, notifier, and workqueue APIs. It includes `mtk_eth_soc.h` for all MediaTek register/capability/data-structure definitions and `mtk_wed.h` for WED integration. It also calls helper families implemented in other objects linked by the Makefile, including PPE, offload, WED, and path setup functions.

## Integration Points

- Kconfig selects the subsystems this file uses, and the Makefile links it into `mtk_eth.o` with `mtk_eth_path.o`, PPE, and optional WED objects.
- Device tree supplies compatible strings, child MAC nodes, `reg` MAC IDs, `phy-mode`, `mdio-bus`, `mediatek,ethsys`, optional `mediatek,infracfg`, `mediatek,sgmiisys`, `mediatek,pctl`, SRAM, WED, interrupt names, clocks, and coherency controls.
- Phylink integrates MAC state with PHY/PCS configuration and invokes the path setup helpers from `mtk_eth_path.c`.
- Netdev callbacks expose open/stop/xmit/MTU/MAC address/ioctl/XDP/TC/stats behavior to the networking stack.
- NAPI and IRQ handlers integrate RX/TX completion processing with PDMA/QDMA interrupt masks and Net DIM interrupt moderation.
- Page pool and XDP integrate with the RX buffer lifecycle on NETSYS v2+ hardware.
- PPE and WED integration is driven by SoC offload capabilities and initialized during probe/open.
- DSA integration affects queue selection, special-tag handling, metadata destinations, and queue rate shaping for lower DSA user devices.

## Risks

- Two or more netdevs share DMA rings and interrupt/NAPI state. Refcounting, queue stopping, reset state, and locking around `page_lock` must remain correct to avoid use-after-free, double-start, or ring corruption.
- Descriptor formats and register offsets vary by SoC generation. The SoC capability flags, `mtk_reg_map`, descriptor sizes, and v1/v2 descriptor writers must stay synchronized.
- RX ownership is complex when page pool, XDP, DMA sync, SKB recycling, and descriptor refill interact; mistakes can leak pages, reuse buffers early, or corrupt DMA mappings.
- Reset recovery stops and reopens netdevs under RTNL while coordinating WED reset notifications and PPE link-down/link-up preparation; races here can leave hardware or phylink state inconsistent.
- Hardware LRO and XDP are mutually exclusive in setup, and MTU is constrained by page-pool buffer size when XDP is active.
- Probe has many staged resources. Error paths must unwind SGMII, WED, hardware init, PPE, MDIO, netdev allocation, and NAPI in the right order.
- MDIO and DMA busy-wait paths can time out; callers generally convert these into probe/open failures or reset attempts.
- Register writes often require ordering via `wmb()`, sleeps, or polling; removing those barriers/delays would be risky.

## Test/Build Signals

- Build `CONFIG_NET_MEDIATEK_SOC=y/m` with and without `CONFIG_NET_MEDIATEK_SOC_WED`, `CONFIG_DEBUG_FS`, `CONFIG_NET_DSA`, and `COMPILE_TEST` to cover object composition and conditional code.
- Probe tests should cover all compatible strings in `of_mtk_match[]` enough to validate required clocks, regmaps, IRQ styles, SGMII PCS, SRAM, and MDIO discovery.
- Runtime smoke tests should include netdev registration, link up/down through phylink, DHCP or ping traffic, VLAN TX/RX, checksum offload, TSO/GSO, MTU changes, ethtool stats, EEE/pause settings, and MAC address changes.
- DMA tests should stress simultaneous traffic on multiple MACs, QDMA and PDMA SoCs, queue stop/wake behavior, TX timeout, and reset monitor recovery.
- RX/XDP tests should cover XDP PASS, DROP, REDIRECT, TX, and `ndo_xdp_xmit`, plus rejection of XDP with HWLRO or too-large MTU.
- Offload/DSA tests should validate PPE start/stop, PPE MTU updates, DSA special-tag handling, lower-device speed notifier behavior, and WED initialization on capable SoCs.
