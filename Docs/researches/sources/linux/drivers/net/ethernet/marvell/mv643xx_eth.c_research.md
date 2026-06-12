# Research: sources/linux/drivers/net/ethernet/marvell/mv643xx_eth.c

## Purpose

`mv643xx_eth.c` implements the legacy Marvell Discovery/MV643XX/Orion Ethernet MAC driver. It registers a shared platform driver for controller-wide registers and a per-port Ethernet platform driver for each MAC port. The per-port driver exposes a Linux `net_device` with NAPI RX/TX processing, DMA descriptor rings, checksum/TSO offloads, multicast/unicast filtering, PHY handling through phylib, ethtool operations, interrupt coalescing, and platform/Device Tree glue.

The shared half owns the common register base, MBUS DRAM window programming, controller clock, and hardware capability inference. The port half owns packet datapath state, queue rings, MAC address filters, PHY connection, interrupt handling, and netdev lifecycle.

## Important APIs and Data Structures

- `struct mv643xx_eth_shared_private`: controller-wide state, including the shared register base, MBUS window protection bits, optional clock, inferred RX coalescing field size, TX bandwidth-control register layout, and TX checksum limit.
- `struct mv643xx_eth_private`: per-netdev state. It links to the shared object, records port number/base, timers, NAPI state, interrupt work bits, RX/TX queue arrays, PHY/netdev pointers, clock rate, and SRAM descriptor settings.
- `struct rx_queue` and `struct tx_queue`: software ownership of ring indices, ring sizes, descriptor DMA memory, RX skb slots, TX skb completion queue, TSO header buffer, and TX counters.
- `struct rx_desc` and `struct tx_desc`: hardware DMA descriptor layouts with endian-specific field ordering. Descriptor ownership is controlled with `BUFFER_OWNED_BY_DMA`; RX/TX first/last/checksum/error bits drive datapath decisions.
- Netdev operations: `mv643xx_eth_open`, `mv643xx_eth_stop`, `mv643xx_eth_xmit`, `mv643xx_eth_set_rx_mode`, `mv643xx_eth_set_mac_address`, `mv643xx_eth_ioctl`, `mv643xx_eth_change_mtu`, `mv643xx_eth_set_features`, `mv643xx_eth_tx_timeout`, and `mv643xx_eth_get_stats`.
- Ettool operations: link settings via PHY or direct port-status reads, WoL forwarding to PHY, coalescing, ring sizing, driver info, string/stat export, timestamp info, and feature toggles.

## Control Flow

Probe is split. `mv643xx_eth_shared_probe()` maps the shared register space, enables the shared clock, optionally programs MBUS windows from `mv_mbus_dram_info()`, creates child port platform devices when probed from Device Tree, sets the TX checksum limit, and infers hardware parameters by probing writable register bits. `mv643xx_eth_probe()` consumes `struct mv643xx_eth_platform_data`, allocates an 8-queue-capable Ethernet device, derives the per-port register base, applies Kirkwood-specific interface bits, obtains clocks, initializes ring parameters and queue counts, connects to a PHY if present, initializes serial-control registers, installs NAPI/timers/workqueue, configures features and MTU limits, programs SDMA/coalescing defaults, and registers the netdev.

Open first clears interrupt causes and requests the shared IRQ. It recalculates RX skb size, enables NAPI, initializes/refills RX queues, initializes TX queues, starts MIB polling, calls `port_start()`, and unmasks normal and extended interrupts. `port_start()` resets/starts the PHY when present, enables the serial port, configures link forcing for phyless operation, initializes TX rate and queue priority/rate controls, applies RX checksum feature state, installs address filters, writes RX descriptor pointers, and enables RX queues.

The RX interrupt path sets work bits in `mv643xx_eth_collect_events()`, masks interrupts in `mv643xx_eth_irq()`, and schedules NAPI. `mv643xx_eth_poll()` services link events, TX end recovery, TX reclaim, RX packet processing, and RX refill in small chunks until the budget is exhausted. `rxq_process()` consumes descriptors no longer owned by DMA, unmaps buffers, validates first/last/error bits, adjusts for the hardware's two-byte RX padding and FCS, sets `CHECKSUM_UNNECESSARY` when indicated, and hands packets to GRO. `rxq_refill()` allocates skbs, DMA maps them, assigns descriptors back to hardware, and marks OOM state when allocation fails.

The TX path starts at `mv643xx_eth_xmit()`, selects the skb queue, linearizes small unaligned fragments if required, then uses `txq_submit_tso()` for GSO or `txq_submit_skb()` for normal skbs. Submission fills descriptors, maps DMA buffers, queues the skb for completion, uses write barriers before the first ownership handoff and hardware kick, updates counters, and stops the netdev queue at the threshold. Completion is interrupt/NAPI driven through `txq_reclaim()`, which unmaps DMA buffers, frees completed skbs when the interrupt marker descriptor is reached, handles TX errors, and wakes queues via `txq_maybe_wake()`.

Stop masks interrupts, disables NAPI, deletes OOM and MIB timers, stops the PHY, frees IRQs, resets the port, snapshots stats, and deinitializes RX/TX rings. MTU and ring changes stop/reopen the interface when running. TX timeout schedules work that stops queues, resets/restarts the port, and wakes queues.

## Dependencies

- Linux networking core: `net_device`, `net_device_ops`, NAPI, GRO, skb APIs, netdev queues, feature flags, and ethtool.
- DMA and memory APIs: coherent descriptor allocation, streaming DMA map/unmap, barriers, skb allocation, and optional descriptor SRAM mapping with `ioremap()`.
- Phylib and MDIO: `of_phy_connect()`, `phy_connect()`, `phy_start()`, `phy_stop()`, `phy_mii_ioctl()`, PHY ethtool helpers, and the bus id convention used to scan `"orion-mdio-mii"`.
- Platform/OF glue: platform devices/resources/IRQs, `mv643xx_eth_platform_data`, Device Tree child port creation, `of_get_mac_address()`, `of_get_phy_mode()`, `of_parse_phandle()`, and OF IRQ helpers.
- Marvell MBUS support: `mv_mbus_dram_info()` provides DRAM decode windows for DMA reachability.
- Clocks and timers/workqueues: optional controller/per-port clocks, MIB timer, RX OOM timer, and TX timeout work.

## Integration Points

- The shared driver named `MV643XX_ETH_SHARED_NAME` and the per-port driver named `MV643XX_ETH_NAME` are registered together through `platform_register_drivers()`.
- Device Tree shared nodes with compatible `"marvell,orion-eth"` or `"marvell,kirkwood-eth"` can spawn per-port platform devices. Child properties configure port number, IRQ, MAC, queue sizes/counts, optional SRAM, PHY handle, fixed speed/duplex, and interface mode.
- PHY access depends on either an explicit DT PHY node or scanning the MDIO bus named `orion-mdio-mii`; that bus is implemented by `mvmdio.c`.
- The netdev integrates with ethtool for link settings, coalescing, ring size, WoL, and stats. Feature flags expose scatter-gather, IPv4 checksum, TSO, RX checksum, VLAN feature inheritance, and unicast filtering.
- Hardware address filtering maps unicast low-nibble entries and multicast CRC/special tables to the selected receive path.

## Risks

- Descriptor ownership and ordering are barrier-sensitive. The code relies on `rmb()`, `wmb()`, and careful delayed writes of first TX descriptor command/status fields to avoid DMA seeing partially initialized descriptors.
- DMA mapping failures are inconsistently recoverable. Normal TX fragment failures unwind mappings, but the TSO error path explicitly notes incomplete descriptor release work.
- RX assumes packets fit a single descriptor; multi-descriptor RX is treated as an error and dropped.
- `phy_scan()` depends on a fixed MDIO bus id string. Renaming or changing MDIO registration semantics can break auto-detection on non-DT paths.
- MTU/ring reconfiguration while running performs full stop/open cycles and can leave the interface down on allocation failure.
- Hardware capability inference writes test values into port-0 register offsets; this is intentional but risky if applied to unexpected hardware.
- TX queue thresholds depend on `MV643XX_MAX_SKB_DESCS`; too-small ring requests are clamped because the driver must reserve room for a worst-case skb/TSO submission.

## Test and Build Signals

- Build coverage requires the Marvell MV643XX Ethernet driver and its platform dependencies, including phylib, DMA mapping, OF/OF_IRQ paths where enabled, and optional MBUS/clock support.
- Useful compile signals are endian builds, OF and non-OF configurations, `CONFIG_NET_POLL_CONTROLLER`, and PHY-less versus PHY-backed paths.
- Runtime smoke tests should verify probe of the shared driver and child ports, IRQ delivery, link up/down events, DHCP or ping traffic, TX completion reclamation, RX refill under pressure, and clean open/stop cycles.
- Datapath validation should cover normal RX/TX, scatter-gather, IPv4 checksum offload, TSO, RX checksum toggling, multicast/promiscuous mode changes, MTU changes, ring size changes, and TX timeout recovery.
- Ettool checks should read/set coalescing, ring parameters, link settings, WoL behavior through PHY, and statistics. MDIO integration should be tested with the `orion-mdio` provider present.
