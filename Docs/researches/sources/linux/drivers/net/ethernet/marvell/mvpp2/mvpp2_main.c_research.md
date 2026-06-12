# Research: sources/linux/drivers/net/ethernet/marvell/mvpp2/mvpp2_main.c

## Purpose

`mvpp2_main.c` is the main Linux network driver implementation for Marvell PPv2 Ethernet controllers. It binds PPv2.1, PPv2.2, and PPv2.3 platform devices, initializes shared packet-processor hardware, creates per-port `net_device` instances, configures MAC/PCS/COMPHY state, manages buffer-manager pools and RX/TX rings, and implements the packet fast paths used by NAPI, `ndo_start_xmit`, XDP, ethtool, phylink, PTP timestamping, VLAN filtering, RSS, and flow control.

The file is the operational center of the driver. Register definitions, structure declarations, parser support, classifier support, debugfs, and TAI/PTP helpers live in companion files and headers, while this file wires those pieces into probe/open/stop/remove and the actual receive/transmit paths.

## Important APIs and Data Structures

- `struct mvpp2`: controller-wide state from `mvpp2.h`, including MMIO windows (`swth_base`, `iface_base`, `lms_base`, `cm3_base`), hardware version, clock rate, port list, aggregate TX queues, buffer-manager pools, page pools, spinlocks, flow-control state, and statistics workqueue.
- `struct mvpp2_port`: per-netdev state, including port IDs, queue counts, RX/TX queue arrays, phylink/PCS state, COMPHY handle, MAC base, stats base, buffer pools, hardware timestamp queues, XDP program, per-CPU state, interrupt vectors, MTU-derived packet size, and feature flags.
- `struct mvpp2_rx_queue`, `struct mvpp2_tx_queue`, and `struct mvpp2_txq_pcpu`: ring state, DMA descriptor memory, queue IDs, software producer/consumer indexes, TX completion bookkeeping, reserved descriptor counts, TSO header buffers, and per-thread buffers.
- `struct mvpp2_bm_pool`: buffer-manager pool metadata, including DMA-coherent pointer table, packet/buffer/fragment sizes, current buffer count, and port membership.
- `struct mvpp2_queue_vector`: IRQ/NAPI binding for either shared or per-thread queue vectors. It records the hardware thread, RX queue range, IRQ, NAPI instance, and affinity mask.
- `struct mvpp2_ethtool_counter`: ethtool statistic descriptors for MIB counters, port counters, TXQ/RXQ counters, and XDP software counters.
- `mvpp2_netdev_ops`: exposes `mvpp2_open`, `mvpp2_stop`, `mvpp2_tx`, `mvpp2_set_rx_mode`, `mvpp2_set_mac_address`, `mvpp2_change_mtu`, `mvpp2_get_stats64`, VLAN operations, feature changes, XDP setup/xmit, and hardware timestamp get/set to the networking core.
- `mvpp2_eth_tool_ops`: exposes ethtool coalescing, ring size, stats, pause, link settings, RSS/RFS, EEE, and timestamp capabilities.
- `mvpp2_phylink_ops`, `mvpp2_phylink_gmac_pcs_ops`, and `mvpp2_phylink_xlg_pcs_ops`: connect the driver to phylink and PCS state handling.
- `mvpp2_driver`: platform driver with OF matches for `marvell,armada-375-pp2` and `marvell,armada-7k-pp22`, plus ACPI match `MRVL0110` when ACPI is enabled.

## Control Flow

Driver registration starts in `mvpp2_driver_init()`, which registers `mvpp2_driver`. `mvpp2_probe()` allocates the controller state, identifies the hardware version, maps MMIO resources, prepares clocks or ACPI clock frequency, configures DMA masks, computes active ports from firmware child nodes, initializes shared locks, and calls `mvpp2_init()`.

`mvpp2_init()` configures MBUS windows, AXI attributes, PHY polling behavior, aggregate TX queues, FIFO partitioning, TX snooping, buffer-manager pools, parser defaults, and classifier defaults. Buffer manager setup runs through `mvpp2_setup_bm_pool()`, `mvpp2_bm_init()`, `mvpp2_bm_pools_init()`, and `mvpp2_bm_pool_create()`. On PPv2.3 it also enables 8-pool mode and RX FIFO flow-control thresholds.

For each firmware port node, `mvpp2_port_probe()` allocates a multi-queue Ethernet device, reads `port-id`, `gop-port-id`, PHY mode, optional COMPHY, IRQ layout, and MAC address, initializes queue vectors, allocates per-CPU stats, calls `mvpp2_port_init()`, configures netdev features, sets up phylink or ACPI compatibility mode, and registers the netdev. `mvpp2_port_init()` disables the hardware port, allocates logical RX/TX queue objects, maps physical queue IDs, configures RX IRQ groups, applies default scheduler/port/classifier/RSS state, initializes software buffer pools, and clears accumulated ethtool stats.

When userspace opens the interface, `mvpp2_open()` programs parser accept entries for broadcast and the device address, sets parser tag/default flow state, allocates and initializes RX rings with `mvpp2_setup_rxqs()`, TX rings with `mvpp2_setup_txqs()`, requests queue-vector IRQs, connects phylink PHYs where applicable, requests link/PTP IRQs, unmasks interrupts, starts the device through `mvpp2_start_dev()`, and schedules periodic hardware-stat collection.

`mvpp2_start_dev()` programs TX port maximum size, enables NAPI, enables interrupts, reconfigures PPv2.2+ mode through `mvpp22_mode_reconfigure()`, starts phylink or the ACPI compatibility path, starts netdev TX queues, and clears the driver down-state bit. `mvpp2_stop()` reverses this by stopping the hardware path, masking interrupts, disconnecting phylink, freeing IRQs, cancelling TX completion timers, cleaning RX/TX queues, cancelling stats work, and resetting MAC/PCS state.

The RX hot path begins with `mvpp2_isr()`, which disables the queue-vector interrupt and schedules NAPI. `mvpp2_poll()` reads per-thread RX/TX cause registers, handles misc errors, completes TX if TX IRQs are available, then loops over RX cause bits and calls `mvpp2_rx()`. `mvpp2_rx()` consumes descriptors, resolves the BM pool and DMA buffer, syncs DMA, handles descriptor errors, runs an attached XDP program if present, refills the pool with `mvpp2_rx_refill()`, builds an skb for `XDP_PASS` or no-XDP packets, applies RX checksum status and optional hardware timestamping, sends packets to GRO, updates software stats, flushes XDP redirects, and updates RX queue hardware counters.

The TX hot path is `mvpp2_tx()`. It selects the netdev queue mapping, per-thread TX queue state, and aggregate TX queue, reserves descriptors, handles TSO through `mvpp2_tx_tso()` or maps the skb head/frags directly, prepares checksum and PTP descriptor fields, publishes descriptors through `mvpp2_aggr_txq_pend_desc_add()`, updates stats, stops the netdev queue when the per-CPU queue reaches its stop threshold, and triggers completion cleanup by IRQ or hrtimer. Completion is handled by `mvpp2_tx_done()` and `mvpp2_txq_done()`, which read sent-descriptor counters, unmap/free skb or XDP buffers, decrement software counts, and wake stopped queues when below the wake threshold.

XDP setup enters through `mvpp2_xdp()`, which delegates `XDP_SETUP_PROG` to `mvpp2_xdp_setup()`. XDP requires per-CPU page pools, MTU within one RX buffer, and at least two TX queues per CPU for `XDP_TX`. RX-side execution uses `mvpp2_run_xdp()` for `XDP_PASS`, `XDP_REDIRECT`, `XDP_TX`, `XDP_DROP`, and invalid actions. NDO XDP transmit uses `mvpp2_xdp_xmit()` and `mvpp2_xdp_submit_frame()`.

Phylink control flows through `mvpp2_mac_prepare()`, `mvpp2_mac_config()`, `mvpp2_mac_finish()`, `mvpp2_mac_link_up()`, and `mvpp2_mac_link_down()`. These functions force link down during reconfiguration, switch between GMAC and XLG paths, configure PCS in-band behavior, enable/disable ingress and egress, update MAC flow-control bits, and coordinate CM3/firmware flow control where available.

Removal starts at `mvpp2_remove()`, which cleans debugfs, unregisters each port via `mvpp2_port_remove()`, destroys the stats workqueue, destroys BM pools, frees aggregate TX queue DMA memory, and disables OF clocks.

## Dependencies

This file depends heavily on Linux networking and platform-driver infrastructure: `net_device`, NAPI, skb/GRO, ethtool, phylink, PHY/COMPHY, page pool, XDP/BPF, VLAN offload, PTP timestamping, DMA mapping, platform resources, OF/ACPI firmware nodes, IRQ management, workqueues, hrtimers, per-CPU stats, clocks, regmap/syscon, and MBUS DRAM window helpers.

Internal MVPP2 dependencies are split across `mvpp2.h`, `mvpp2_prs.h`, and `mvpp2_cls.h`. The file calls parser APIs such as `mvpp2_prs_default_init()`, `mvpp2_prs_mac_da_accept()`, `mvpp2_prs_update_mac_da()`, `mvpp2_prs_vid_entry_add()`, and RSS helpers such as `mvpp22_port_rss_init()` and `mvpp22_port_rss_enable()`. It calls classifier APIs such as `mvpp2_cls_init()`, `mvpp2_cls_port_config()`, and ethtool classifier rule helpers. It also integrates with MVPP2 debugfs and TAI/PTP helpers through functions such as `mvpp2_dbgfs_init()`, `mvpp2_dbgfs_cleanup()`, `mvpp22_tai_probe()`, `mvpp22_tai_start()`, `mvpp22_tai_stop()`, and `mvpp22_tai_tstamp()`.

The hardware-facing dependencies are mostly register macros and bit definitions from `mvpp2.h`. The file uses direct `readl()`/`writel()` and wrapper helpers `mvpp2_read()`, `mvpp2_write()`, `mvpp2_thread_read()`, and `mvpp2_thread_write()` to access global and per-thread register windows.

## Integration Points

- Platform bus: `mvpp2_probe()` and `mvpp2_remove()` bind/unbind controller instances described by OF or ACPI.
- Firmware description: `mvpp2_port_probe()` consumes firmware child nodes for port IDs, GOP IDs, IRQ names, PHY modes, MAC addresses, COMPHY, loopback, fixed-link, managed, and PHY handles.
- Linux networking core: `mvpp2_netdev_ops` drives open/stop/transmit/MTU/features/XDP/VLAN/stats operations.
- ethtool: `mvpp2_eth_tool_ops` exposes driver information, coalescing, ring sizes, statistics, pause, link settings, timestamp capabilities, RSS, RFS, and EEE.
- phylink and PCS: phylink selects GMAC or XLG PCS callbacks and calls MAC callbacks during link setup and state changes.
- NAPI and IRQs: queue vectors map hardware thread interrupts to NAPI poll instances; `mvpp2_poll()` is the main interrupt bottom half.
- Buffer manager and page pool: RX buffers are maintained in BM pools, optionally backed by per-CPU page pools to enable XDP and recycle pages.
- XDP/BPF: attached programs run in the RX path; XDP_TX and ndo_xdp_xmit use the same descriptor infrastructure as normal TX with separate queue allocation assumptions.
- PTP/hardware timestamping: hwtstamp netdev ops, PTP interrupt handling, RX descriptor timestamps, and TX timestamp queues integrate with MVPP2 TAI support.
- Parser/classifier/RSS: multicast/unicast filtering, VLAN filtering, RSS contexts, NTUPLE/RFS rules, and default flow setup are delegated to parser/classifier helpers.
- CM3 firmware flow control: `cm3_base` SRAM access coordinates RXQ/BM-pool flow-control state with firmware when available.

## Risks

- Hardware-version branching is dense. PPv2.1, PPv2.2, and PPv2.3 differ in descriptor formats, DMA address fields, FIFO layout, IRQ support, BM pool count, PCS/MAC registers, and flow control. A change that appears local can break only one generation.
- Per-thread register access is subtle. Many registers must be read/written through the correct software-thread window, often with migration disabled via `get_cpu()`, `smp_processor_id()`, NAPI context, or `on_each_cpu()`. Incorrect thread selection can corrupt queue state or miss interrupts.
- DMA and lifetime ordering are high risk. RX buffers move among BM pools, page pools, skb ownership, XDP redirects, and DMA mappings. TX descriptors hold skb, XDP frame, and TSO-header resources until completion. Error paths must unmap and return resources precisely.
- XDP depends on per-CPU pools and DMA direction. Enabling or disabling XDP can force BM pool reinitialization through `mvpp2_bm_switch_buffers()` and `mvpp2_check_pagepool_dma()`. Large MTUs and shared pools intentionally block XDP.
- Queue sizing has hardware alignment and threshold constraints. RX ring sizes are aligned to 16 and bounded by MSS thresholds; TX rings are aligned to 32 and must accommodate worst-case TSO descriptors.
- Flow control depends on optional CM3 SRAM and firmware version. The driver disables global flow control if firmware does not acknowledge updates, and per-port TX pause changes touch RXQ thresholds, BM pool thresholds, and PPv2.3 FIFO thresholds.
- Link handling has two modes. Normal phylink operation and ACPI compatibility mode both call MAC/PCS setup paths, but ACPI bypasses full phylink management. Behavior can diverge when adding link-mode support.
- Statistics are a mix of hardware and software counters. Hardware counters are periodically accumulated into 64-bit storage because registers can overflow quickly; ethtool statistics are not directly comparable to `ifconfig`/rtnl software stats.
- Error paths in probe/open are layered. Resources span devm allocations, explicit IRQ mappings, per-CPU allocations, DMA-coherent memory, phylink objects, registered netdevs, and workqueues. Cleanup order matters.

## Test and Build Signals

- Build coverage should include the Linux kernel configuration that compiles the Marvell PPv2 driver and its dependencies: platform networking, phylink, PHY, page pool, XDP/BPF, ethtool netlink support, PTP timestamping, OF and optionally ACPI.
- Compiler warnings are meaningful for this file because many helper signatures depend on kernel API versions, especially ethtool callbacks, hwtstamp ops, XDP/page-pool APIs, phylink PCS/MAC ops, and hrtimer setup.
- Runtime probe signals include successful platform resource mapping, clock enablement, DMA mask setup, `mvpp2_init()` completion, TAI probe if present, at least one port registered, and log messages showing chosen BM pool mode and MAC address source.
- Interface bring-up signals include `mvpp2_open()` success, IRQ request success, NAPI enabled, phylink connected or valid ACPI link IRQ path, interrupts unmasked, stats work queued, carrier transition, and RX/TX queues starting.
- Packet-path signals include successful ping/traffic, increasing `rtnl_link_stats64` counters, ethtool MIB counters, no repeated RX descriptor errors, no TX timeout warnings from `mvpp2_egress_disable()` or `mvpp2_txq_clean()`, and no BM pool allocation/refill failures.
- Feature-specific signals include MTU changes across normal and jumbo ranges, ethtool ring/coalescing changes while running, VLAN filter add/remove, multicast/promiscuous transitions, RSS/RFS ethtool commands on supported queue mode, XDP attach/pass/drop/redirect/tx cases with per-CPU pools, and hardware timestamp get/set when TAI support is available.
