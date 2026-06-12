# Research: sources/linux/drivers/net/ethernet/cadence/macb_main.c

## Purpose

`macb_main.c` is the core Cadence MACB/GEM Ethernet driver. It implements the platform driver, netdev operations, DMA ring allocation, TX/RX packet paths, interrupt/NAPI handling, phylink and MDIO integration, ethtool support, hardware capability discovery, flow filters, EEE/LPI, TAPRIO/QBV offload, wake-on-LAN, suspend/resume, and multiple SoC-specific initialization paths.

## Important APIs/Data Structures

- Platform driver entry points are `macb_probe()`, `macb_remove()`, `macb_shutdown()`, and the PM callbacks in `macb_pm_ops`.
- Netdev operations are collected in `macb_netdev_ops`; AT91RM9200 EMAC has a separate `at91ether_netdev_ops`.
- `macb_open()` and `macb_close()` allocate/free DMA resources, enable/disable NAPI, initialize hardware, connect/disconnect phylink, power the PHY, and initialize/remove PTP support.
- `macb_start_xmit()` is the main TX entry. It handles checksum preparation, software FCS insertion for special cases, PTP TX request state, LSO header sizing, descriptor accounting, DMA mapping, queue wake/stop, and `TSTART`.
- `gem_rx()` and `macb_rx()` implement the GEM skb-backed RX path and the older MACB fixed-buffer copy path. `macb_rx_poll()` dispatches through `bp->macbgem_ops.mog_rx`.
- `macb_interrupt()` is the shared per-queue IRQ handler; it schedules RX/TX NAPI and delegates errors/WoL to `macb_interrupt_misc()`.
- MDIO APIs include Clause 22 and Clause 45 read/write functions, `macb_mii_init()`, `macb_mdiobus_register()`, and `macb_mii_probe()`.
- Phylink callbacks configure MAC state, link up/down, PCS selection, SGMII/USX PCS behavior, EEE LPI, and supported interface modes.
- Ettool support is split between `macb_ethtool_ops` and `gem_ethtool_ops`; GEM adds hardware statistics, RX flow classification, queue count, timestamp info, and EEE.
- `macb_configure_caps()` combines match-data capabilities with live GEM design configuration registers.
- `macb_config` instances and `macb_dt_ids[]` describe per-compatible features such as jumbo support, PTP, queue disable, QBV, EEE, reset needs, clock quirks, and USRIO layouts.

## Control Flow

Probe maps MMIO, selects match data or `default_gem_config`, initializes clocks, enables runtime PM, detects native I/O endianness, probes queue count from GEM design registers, allocates a multiqueue Ethernet device, fills `struct macb`, detects DMA and MAC capabilities, reads the MAC address and PHY mode, runs the compatible-specific init hook, creates MDIO/phylink state, registers the netdev, and arms work items.

Open resumes runtime PM, calculates RX buffer size from MTU, allocates coherent TX/RX descriptor rings and RX buffers, initializes rings, programs queue base registers, enables NAPI, resets/configures hardware, powers/configures the PHY, connects phylink, starts TX queues, and registers PTP if available. Close reverses that path: stop TX, disable NAPI, cancel LPI work, stop/disconnect phylink, power off PHY, reset hardware, free rings/buffers, remove PTP, and drop runtime PM.

Transmit starts in `macb_start_xmit()`. The driver normalizes checksum fields, may append padding/FCS, counts required descriptors across linear data and fragments, stops the subqueue if the ring lacks space, maps the skb through `macb_tx_map()`, writes descriptors in reverse order to avoid hardware racing incomplete descriptors, timestamps the skb in software, accounts the sent queue, wakes LPI, and kicks transmission with `MACB_BIT(TSTART)`. Completion runs under TX NAPI through `macb_tx_complete()`, which observes `TX_USED`, performs PTP TX timestamp completion when requested, unmaps DMA, frees skbs, updates stats, advances `tx_tail`, and wakes stopped subqueues.

Receive is generation-specific. GEM uses `gem_rx_refill()` to maintain skb-backed DMA buffers and `gem_rx()` to unmap a completed descriptor, set protocol and checksum state, apply PTP RX timestamps, update stats, and submit to GRO. Older MACB uses preallocated coherent RX buffers; `macb_rx()` scans SOF/EOF fragments, calls `macb_rx_frame()` to copy into a fresh skb, and resets the RX queue on corruption. `macb_rx_poll()` re-enables RX interrupts only after NAPI completion and explicitly checks for packets that arrived while interrupts were disabled.

Interrupt handling reads the queue ISR, disables RX/TX completion interrupts before scheduling the matching NAPI pollers, records `TXUBR` restart needs, clears interrupt bits according to the hardware clear mode, handles TX errors with queued work, handles RX used-buffer errata by toggling RX, updates overrun stats, schedules HRESP bus-error recovery, and dispatches MACB/GEM WoL interrupts. The HRESP recovery work stops queues, disables engines, reinitializes rings and buffers, reenables interrupts, and restarts carrier/queues.

## Dependencies

This file depends on Linux netdev, NAPI, DMA mapping, coherent allocation, phylink, MDIO, device tree, platform devices, PM runtime, clock framework, PHY framework, reset framework, ethtool, PTP hooks from `macb.h`/`macb_ptp.c`, traffic-control TAPRIO offload APIs, CRC32, and several SoC integration APIs such as ZynqMP firmware calls. It also depends heavily on the register, descriptor, bitfield, statistics, capability, and private-state definitions in `macb.h`.

## Integration Points

The platform-driver name `macb` is the bind target for both device-tree described devices and the PCI wrapper in `macb_pci.c`. Device tree compatible strings map to `struct macb_config` records in `macb_dt_ids[]`. The MDIO/phylink layer owns PHY discovery, fixed-link handling, link-mode validation, ethtool link settings, EEE, and MII ioctls. Optional PTP support is integrated through `struct macb_ptp_info` and the `CONFIG_MACB_USE_HWSTAMP` guarded `gem_ptp_info`. Ettool integrates statistics, registers, WoL, rings, flow rules, timestamp capabilities, and EEE. Traffic control integrates TAPRIO offload through `ndo_setup_tc` when QBV capability sets `NETIF_F_HW_TC`. Runtime and system PM integrate with wakeup, clocks, phylink, NAPI, PTP, and saved USRIO/screener state.

## Risks

DMA descriptor layout is conditional on GEM/MACB generation, 64-bit DMA, and PTP extensions; ring indexing, allocation sizes, and descriptor programming must remain consistent. TX descriptors are intentionally written in reverse order and guarded by memory barriers, so reordering can introduce hardware races. RX interrupt re-enable has explicit lost-wakeup handling; removing the pending checks could stall traffic. PM paths have to coordinate clocks, PTP removal/reinit, phylink state, NAPI, WoL queue tie-off, and PHY lifetime. SoC-specific caps can enable features that the live GEM design registers do not support, so capability discovery must stay conservative. TAPRIO programming validates timing against current link speed and hardware field widths; bad conversion could produce invalid gate schedules. Flow filters depend on scarce GEM screener/compare registers and only support unmasked IPv4 tuple fields.

## Test/Build Signals

Build signals should cover MACB-only and GEM configs, `CONFIG_MACB_USE_HWSTAMP` on/off, `CONFIG_NET_POLL_CONTROLLER`, 32-bit and 64-bit DMA-address architectures, and compatible-specific init paths. Runtime smoke tests include successful probe and `register_netdev()`, link negotiation through phylink, traffic over TX/RX rings, MTU changes while down, ethtool register/stat/ring operations, multicast/promiscuous mode changes, suspend/resume with and without WoL, and clean remove/unbind. GEM-specific tests should cover checksum offload, SG/TSO/UFO constraints, PTP timestamping, ntuple filters, EEE, multiqueue interrupts, jumbo MTU, and TAPRIO offload on QBV-capable hardware. Error-path signals include DMA allocation failure cleanup, TX DMA map failure cleanup, HRESP recovery, RX overrun accounting, and MDIO timeout handling.
