# Research: sources/linux/drivers/net/ethernet/marvell/mvneta.c

## Purpose

`mvneta.c` implements the Marvell NETA Ethernet MAC driver for Armada 370, Armada XP, Armada 3700, and Armada AC5-style SoCs. It exposes a multi-queue Linux `net_device` with DMA descriptor rings, NAPI polling, per-CPU interrupt handling on older SoCs, phylink-based PHY/PCS/MAC management, checksum and TSO offloads, optional hardware buffer manager support, page_pool-backed software RX buffers, XDP support, ethtool controls/statistics, traffic-class queue mapping and rate limiting, suspend/resume, and CPU hotplug integration.

Compared with the older `mv643xx_eth.c`, this driver has a richer datapath and phylink model. It supports software buffer management through page_pool and optional hardware buffer management through `mvneta_bm`.

## Important APIs and Data Structures

- `struct mvneta_port`: central per-netdev state. It records the register base, queue arrays, per-CPU NAPI/stats storage, default RX queue, phylink and PCS objects, optional COMPHY, optional buffer-manager pools, feature limits, RSS indirection table, SoC flags, clocks, MBUS data, XDP program, and synchronization state.
- `struct mvneta_tx_queue`: per-TX-ring state with descriptor memory, buffer metadata array, ring indices, pending descriptor batching, thresholds, TSO header pages, completion coalescing, and CPU affinity mask.
- `struct mvneta_rx_queue`: per-RX-ring state with descriptor memory, page_pool and XDP RXQ info, software buffer pointer array, ring indices, refill tracking, and RX coalescing settings.
- `struct mvneta_tx_desc` and `struct mvneta_rx_desc`: endian-specific hardware descriptor layouts. TX command bits encode first/last descriptors, checksum mode, zero padding, L3/L4 fields, and TSO segmentation pieces. RX status bits encode first/last, errors, checksum state, L3 type, and hardware buffer pool id.
- `struct mvneta_pcpu_port` and `struct mvneta_pcpu_stats`: per-CPU NAPI interrupt state and lockless 64-bit stats exported through rtnl/ethtool.
- Netdev operations: open/stop, transmit, RX mode and MAC address setting, MTU change, feature fixing, stats64, phylink MII ioctl, BPF/XDP setup, XDP xmit, and TC setup.
- Phylink operations: PCS state/config/restart, MAC prepare/config/finish/link up/link down, EEE LPI enable/disable, and PCS selection.

## Control Flow

`mvneta_probe()` allocates a multi-queue Ethernet device, reads `phy-mode`, maps registers, detects Armada 3700/AC5 behavior, maps IRQ, enables core and bus clocks, builds phylink configuration and supported interface masks, creates phylink, allocates per-CPU port and stats storage, chooses the MAC address from Device Tree, hardware, or random generation, reads TX checksum limit policy, configures MBUS windows, optionally attaches hardware buffer-manager pools, initializes default RX offset behavior, calls `mvneta_init()`, powers up the port, installs NAPI instances, sets netdev feature flags and MTU limits, registers the netdev, and stores the netdev in platform data.

`mvneta_init()` disables the port, resets default hardware state, allocates queue arrays, and initializes per-queue defaults. `mvneta_defaults_set()` clears/masks interrupts on every CPU, sets CPU queue maps, resets DMA engines, chooses acceleration mode based on hardware buffer manager availability, configures SDMA, disables hardware PHY polling, resets address filters, enables queue interrupt sources, and clears MIB counters.

Open computes packet size, allocates and initializes RX queues, allocates TX queues, requests either one shared IRQ on Armada 3700/AC5 or per-CPU IRQs on other SoCs, enables per-CPU interrupts and CPU hotplug callbacks where applicable, attaches the PHY through `phylink_of_phy_connect()`, then calls `mvneta_start_dev()`. Start configures the interface/COMPHY, sets RX/TX maximum sizes, enables the MAC, enables NAPI, unmasks interrupts from each CPU, enables link-change causes, starts phylink, starts TX queues, and clears the down bit.

Interrupt handling differs by SoC. Armada 3700-style systems use a regular ISR that masks `MVNETA_INTR_NEW_MASK` and schedules a single NAPI. Other systems use `request_percpu_irq()`, disable the per-CPU IRQ in the ISR, and schedule that CPU's NAPI. `mvneta_poll()` reads the new-cause register, handles misc link/PHY status changes via phylink PCS notification, processes TX completions, selects an RX queue from cause bits plus deferred cause state, runs either software-buffer or hardware-buffer RX, and re-enables interrupts when work is complete.

Software RX (`mvneta_rx_swbm()`) reads occupied descriptors, uses page_pool pages, supports multi-descriptor packets/fragments, prepares an `xdp_buff`, runs XDP when installed, builds an skb on XDP_PASS/no XDP, sets checksum state, feeds GRO, updates per-CPU stats, refills descriptors in batches, and updates hardware descriptor counters. Hardware-buffer RX (`mvneta_rx_hwbm()`) returns buffers to BM pools, copies small frames when below `rx_copybreak`, refills BM pools before consuming large buffers, builds skbs, and updates stats.

TX starts in `mvneta_tx()`. It selects a queue from skb mapping, handles TSO through `mvneta_tx_tso()` or normal skb/fragments through descriptors, maps DMA buffers, tracks the skb/xdp frame in `txq->buf`, batches hardware doorbells through `txq->pending` and `netdev_xmit_more()`, stops the queue at thresholds, and updates per-CPU stats. TX completion reads sent descriptor counts, decrements hardware counters, frees/unmaps buffers through `mvneta_txq_bufs_free()`, and wakes stopped queues below the wake threshold. XDP TX and ndo_xdp_xmit share `mvneta_xdp_submit_frame()`.

Stop marks the device down, stops phylink and NAPI, masks interrupts, stops MAC activity, disables the port, clears interrupt causes, resets TX/RX DMA, powers off COMPHY, disconnects PHY, removes CPU hotplug instances, frees IRQs, and destroys queues. MTU/ring/XDP changes restart the device when needed to rebuild page_pool and descriptor state.

## Dependencies

- Networking core: netdev, NAPI, GRO, multi-queue TX, XPS, ethtool, rtnl stats64, TC mqprio offload, skb and TSO helpers.
- PHY stack: phylink, phylink PCS/MAC APIs, OF PHY connection, EEE/WoL helpers, MII ioctl bridging, and optional COMPHY through the generic PHY framework.
- DMA and memory: coherent descriptor allocation, streaming DMA, page_pool, XDP RXQ registration, xdp frame conversion/redirect/return, and per-CPU stats synchronization.
- Marvell platform support: `mvneta_bm.h` hardware buffer manager helpers, MBUS DRAM/window APIs, Armada-compatible Device Tree bindings, clocks, platform IRQ mapping, and SoC-specific register behavior.
- CPU hotplug and interrupts: dynamic CPUHP states, per-CPU IRQ enable/disable, `on_each_cpu()`, `smp_call_function_single()`, and spinlock-protected queue/interrupt remapping.

## Integration Points

- Device Tree compatibles include `"marvell,armada-370-neta"`, `"marvell,armada-xp-neta"`, `"marvell,armada-3700-neta"`, and `"marvell,armada-ac5-neta"`.
- PHY and PCS integration is phylink-first. `mvneta_mdio_probe()` calls `phylink_of_phy_connect()`, and PCS events are reported through `phylink_pcs_change()`. The MDIO provider may be `mvmdio.c`.
- Optional `buffer-manager`, `bm,pool-long`, and `bm,pool-short` properties connect the port to Marvell hardware buffer-manager pools. XDP is disabled when hardware BM is active.
- COMPHY is optional and allows switching SGMII/1000BASE-X/2500BASE-X modes through `phy_set_mode_ext()` and `phy_power_on()`.
- Ettool integrates link settings, pause, WoL, EEE, coalescing, ring sizing, RSS indirection, RX queue count, strings/stats, and page_pool stats when using software BM.
- TC mqprio offload maps VLAN priorities to RX queues and can configure per-queue TX rate limiting, subject to hardware resolution and bounds.
- Module parameters `rxq_number`, `txq_number`, `rxq_def`, and `rx_copybreak` control queue counts/default queue and small-frame copy threshold.

## Risks

- The driver has two substantially different RX memory models. Software BM uses page_pool/XDP and can support XDP fragments; hardware BM uses BM pools and explicitly rejects XDP setup. Changes must preserve both paths.
- Per-CPU interrupt routing and CPU hotplug are delicate. Queue-to-CPU maps, NAPI synchronization, interrupt masks, and `is_stopped` locking must stay coherent during online/offline transitions and stop/open.
- Descriptor counter updates are limited to 255 descriptors per hardware write in multiple paths, so batching logic must split larger updates correctly.
- MTU changes rebuild queues and may fall back from hardware BM to software BM if BM pool resizing fails. XDP programs without fragment support reject large MTUs.
- TX DMA unwinding for TSO/fragments must keep descriptor indices, buffer metadata, and mappings consistent. Queue stop/wake thresholds depend on worst-case descriptor consumption.
- Phylink mode changes require forcing link down before changing interface or in-band negotiation state. Incorrect sequencing can leave the MAC in the wrong PCS/GMAC mode.
- Armada 3700/AC5 use a different interrupt model from older Armada devices, and feature changes must account for `neta_armada3700`.
- Some ethtool/TC settings modify live queue mappings or rate registers while traffic may be active; the code masks interrupts and synchronizes NAPI where required.

## Test and Build Signals

- Build coverage should include phylink, generic PHY/COMPHY, page_pool, XDP/BPF, TC mqprio, CPU hotplug, OF, clocks, and the optional `mvneta_bm` path.
- Probe tests should cover each compatible string, valid and invalid `phy-mode`, absent/present COMPHY, IRQ mapping failures, clock failures, Device Tree MAC and hardware/random MAC fallback, and buffer-manager fallback to software BM.
- Runtime datapath tests should cover open/stop cycles, link negotiation through phylink, interrupt delivery on Armada 3700-style single IRQ and per-CPU IRQ systems, RX/TX traffic, TX completion wakeups, GRO, checksum offload, TSO, fragmented skbs, and multicast/promiscuous filtering.
- XDP tests should cover program attach/detach, XDP_PASS, DROP, REDIRECT, TX, ndo_xdp_xmit, fragments, MTU restrictions, and rejection when hardware BM is active.
- Reconfiguration tests should exercise MTU changes, ethtool ring changes, coalescing updates, RSS/default RX queue changes, EEE/WoL controls, suspend/resume, CPU online/offline, and TC mqprio queue/rate setup.
- Statistics checks should compare rtnl stats, ethtool hardware counters, per-CPU software counters, XDP counters, and page_pool stats in software BM mode.
