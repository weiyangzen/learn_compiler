# Research: sources/linux/drivers/net/ethernet/freescale/gianfar.c

## Purpose

`gianfar.c` is the core platform/netdev driver for Freescale Gianfar/eTSEC Ethernet controllers. It binds OF platform devices, interprets device-tree queue/group topology, initializes hardware registers, manages DMA descriptor rings, connects PHY state to MAC configuration, handles Tx/Rx NAPI paths, services interrupts, supports hardware timestamp toggling, and implements suspend/resume plus wake-on-LAN hardware setup.

The file is centered on the Linux networking lifecycle: `gfar_probe()` allocates and registers the `net_device`; `gfar_enet_open()` attaches PHY, requests IRQs, and starts DMA; `gfar_close()` stops DMA, disconnects PHY, and frees IRQs; packet traffic flows through `gfar_start_xmit()`, `gfar_clean_tx_ring()`, `gfar_clean_rx_ring()`, and group NAPI pollers.

## Important APIs/Data Structures

- `struct net_device_ops gfar_netdev_ops`: exports the driver to the network stack through open, stop, transmit, MTU change, feature change, Rx mode, timeout, ioctl, stats, MAC address, timestamp, and optional netpoll callbacks.
- `struct platform_driver gfar_driver`: OF platform binding with compatible strings `"gianfar"` and `"fsl,etsec2"`.
- `struct gfar_private`: private driver state from `gianfar.h`; this file fills its queue arrays, group array, device flags, PHY nodes, coalescing state, WoL flags, filer shadow table, and reset state bits.
- `struct gfar_priv_tx_q` and `struct gfar_priv_rx_q`: per-queue rings and software metadata. Tx tracks `cur_tx`, `dirty_tx`, SKB slots, BQL byte accounting, and free BD count. Rx tracks `next_to_clean`, `next_to_use`, `next_to_alloc`, page-backed `gfar_rx_buff` objects, and partial SKB assembly.
- `struct gfar_priv_grp`: interrupt/NAPI grouping. Each group owns mapped registers, IRQ names/numbers, one Rx NAPI instance, one Tx NAPI instance, queue bitmaps, and precomputed `tstat`/`rstat` wake values.
- Hardware entry points from `gianfar.h`: `gfar_read()`, `gfar_write()`, `gfar_write_filer()`, `gfar_write_isrg()`, `gfar_wmb()`, ring flag macros, register bit definitions, and descriptor structs.
- Exported symbols used by the ethtool file: `startup_gfar()`, `stop_gfar()`, `gfar_mac_reset()`, and `gfar_set_features()` is declared externally but implemented in `gianfar_ethtool.c`.

## Control Flow

Probe begins in `gfar_probe()`. It calls `gfar_of_init()` to allocate `alloc_etherdev_mq()`, choose single-queue/single-group mode or multi-queue/multi-group mode, allocate queue objects, parse queue groups and IRQs through `gfar_parse_group()`, read MAC address, model, PHY/TBI phandles, stash options, and capability flags. Probe then installs netdev and ethtool ops, adds NAPI per group, enables feature bits, initializes queue defaults, sets the initial down state, runs `gfar_hw_init()`, registers the netdev, assigns IRQ names, initializes the filer table, and logs ring sizes.

Open runs through `gfar_enet_open()`: `init_phy()` attaches the PHY and configures SGMII/TBI when needed, `gfar_request_irq()` registers either split Tx/Rx/Error interrupts or one combined interrupt, and `startup_gfar()` resets the MAC, allocates coherent descriptor memory and software rings, writes descriptor base registers, clears the down bit, starts DMA/MAC with `gfar_start()`, starts PHY, enables NAPI, and wakes all Tx queues.

Transmit begins in `gfar_start_xmit()`. It selects the Tx queue from `skb->queue_mapping`, determines checksum/VLAN/timestamp needs, reserves FCB/TxPAL headroom when required, validates free descriptors, maps the linear area and fragments for DMA, writes descriptors with memory barriers, stores the SKB in the software ring, updates `num_txbdfree` under `txlock`, possibly stops the subqueue, and pokes `tstat` so hardware polls the ring. Completion is interrupt-driven into `gfar_transmit()`, which masks Tx interrupts and schedules Tx NAPI. `gfar_poll_tx_sq()` clears events, calls `gfar_clean_tx_ring()`, completes NAPI, and unmasks Tx interrupts. Tx cleanup unmaps DMA, extracts hardware timestamps when present, clears descriptor state while preserving wrap, frees SKBs, updates free descriptor count, wakes stopped queues, and reports BQL completions.

Receive starts with preallocated page-backed buffers. `gfar_alloc_skb_resources()` allocates a contiguous coherent Tx/Rx descriptor area and software metadata, then `gfar_init_bds()` initializes Tx descriptors and fills Rx descriptors using `gfar_alloc_rx_buffs()`. Rx interrupts enter `gfar_receive()`, which masks Rx interrupts and schedules Rx NAPI. `gfar_poll_rx_sq()` clears Rx events and calls `gfar_clean_rx_ring()`. Rx cleanup reads completed descriptors, builds SKBs with `build_skb()`, supports multi-descriptor frames, reuses pages when safe, handles descriptor errors through `count_errors()`, strips FCB/padding/FCS, applies checksum/VLAN/timestamp metadata in `gfar_process_frame()`, and delivers via `napi_gro_receive()`. Buffers are replenished in batches and last-free RxBD registers are updated when flow control requires them.

Reset and reconfiguration paths use `GFAR_RESETTING` to serialize disruptive changes. `gfar_change_mtu()`, `reset_gfar()`, hardware timestamp changes, feature changes from the ethtool file, coalescing changes, and ring size changes stop and restart the device when it is up, or reprogram the MAC when it is down.

Interrupt handling is split by hardware capability. Multi-interrupt devices request separate Error, Tx, and Rx handlers; single-interrupt devices request `gfar_interrupt()`, which dispatches based on `IEVENT_*` bits. `gfar_error()` updates netdev and extra stats, handles RMON overflow, ignores magic-packet events as non-errors, and schedules a reset on Tx FIFO underrun.

Power management uses `gfar_suspend()`, `gfar_resume()`, and `gfar_restore()`. Suspend disables NAPI, detaches the netdev, halts DMA, then either enables magic packet wake, rewrites filer rules for unicast wake, or stops PHY. Resume disables wake mode or restores the filer table, restarts DMA/MAC, reattaches the device, and enables NAPI.

## Dependencies

- Linux networking core: `net_device`, NAPI, BQL, `sk_buff`, GRO, VLAN acceleration, netpoll, netdev feature flags, and stats APIs.
- Linux platform/OF APIs: `platform_device`, `of_device_id`, `of_iomap()`, `irq_of_parse_and_map()`, `of_get_ethdev_address()`, `of_get_phy_mode()`, fixed PHY helpers, and phandle parsing.
- PHY/MDIO APIs: `of_phy_connect()`, `phy_start()`, `phy_stop()`, `phy_disconnect()`, `phy_read()`, `phy_write()`, pause negotiation helpers, and SGMII/TBI setup.
- DMA APIs: coherent descriptor allocation, streaming DMA mapping/unmapping for SKB data/fragments, page DMA mapping/syncing for Rx.
- Hardware constants, register layout, descriptors, feature flags, and inline helpers from `gianfar.h`.
- `gfar_ethtool_ops` from `gianfar_ethtool.c` and `gfar_set_features()` implemented there.
- Optional `CONFIG_PPC` errata detection through processor version registers and optional `CONFIG_PM`/`CONFIG_NET_POLL_CONTROLLER` code paths.

## Integration Points

- The net stack enters through `gfar_netdev_ops`, especially `ndo_open`, `ndo_start_xmit`, `ndo_stop`, `ndo_set_rx_mode`, `ndo_change_mtu`, `ndo_get_stats64`, and timestamp callbacks.
- Ethtool integrates through `dev->ethtool_ops = &gfar_ethtool_ops`; the ethtool file calls back into `stop_gfar()`, `startup_gfar()`, and `gfar_mac_reset()` for disruptive settings.
- Device tree controls queue mode, group count, IRQ mapping, MAC address, model-derived capabilities, PHY/TBI links, fixed PHY registration, stashing, magic packet, wake-on-filer, and interface mode fallback.
- PHY link changes enter via `adjust_link()` and update MAC duplex, speed, reduced mode, and pause bits in `gfar_update_link_state()`.
- Hardware filer programming is initialized in this file with `gfar_init_filer_table()` and reused by ethtool classifier/hash configuration and WoL filer setup.
- Suspend/resume integrates with device wakeup settings prepared at probe and configured by ethtool WoL operations.

## Risks

- Ring sizes must remain powers of two because ring indexes use `TX_RING_MOD_MASK(size)` and `RX_RING_MOD_MASK(size)` from `gianfar.h`; incorrect sizes would break wrap arithmetic.
- Descriptor ordering depends on `gfar_wmb()` and read barriers before/after status fields. Moving descriptor writes or software-ring updates can expose partially initialized descriptors to hardware or cleanup.
- `gfar_start_xmit()` has complex error unwinding for mapped fragments and optional timestamp descriptors; changes around FCB/TxPAL lengths risk DMA unmap size mismatches or corrupted frame layout.
- Rx page reuse relies on page refcounts, pfmemalloc checks, offset toggling, and DMA sync ranges. Incorrect reuse can lead to data corruption or unsafe page sharing.
- Filer table state is shadowed in `ftp_rqfcr`/`ftp_rqfpr`; WoL and ethtool paths assume this shadow stays synchronized with hardware.
- Reset serialization uses busy-waiting on `GFAR_RESETTING`; new callers must avoid deadlocks with NAPI, IRQ masking, PHY callbacks, or ethtool mutexes.
- Some capabilities are inferred from the `model` string and device-tree booleans. Misdescribed hardware can enable unsupported checksum, VLAN, coalescing, timer, or filer behavior.
- Error handling in `gfar_enet_open()` returns immediately after PHY or IRQ failures; changes must preserve cleanup symmetry for IRQs, PHY connection, descriptor allocation, and registered fixed links.

## Test/Build Signals

- Compile coverage should include this driver with `CONFIG_GIANFAR` and, where possible, variants for `CONFIG_PM`, `CONFIG_NET_POLL_CONTROLLER`, and `CONFIG_PPC` because this file has conditional errata and PM/netpoll logic.
- Useful static checks include warnings around endian conversions, DMA mapping error paths, `__iomem` pointer use, and descriptor status bit handling.
- Runtime smoke signals are successful platform probe, `register_netdev()`, printed MAC address, NAPI enabled message, and per-queue ring size logs.
- Functional validation should exercise link up/down, Tx/Rx traffic, multicast/promiscuous mode changes, MTU changes, checksum/VLAN toggles, hardware timestamp set/get, coalescing and ring changes via ethtool, Tx timeout reset, and suspend/resume with and without WoL.
- Error-path validation should cover failed Rx allocation, DMA mapping failures, IRQ request failures, PHY attach failure, and Rx/Tx error interrupt accounting.
