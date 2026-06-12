# Research: sources/linux/drivers/net/ethernet/marvell/sky2.c

## Purpose

`sky2.c` implements the Linux PCI Ethernet driver for Marvell Yukon-2 Gigabit Ethernet adapters. It handles device discovery, reset, power management, PHY setup, MAC and FIFO configuration, DMA descriptor rings, transmit and receive paths, interrupt/NAPI polling, error recovery, ethtool operations, Wake-on-LAN, and module registration.

The driver is explicitly scoped to Yukon-2 generation hardware and avoids some vendor-driver features such as link fail-over, leaving higher-level link management to the networking stack. It uses command/list-element rings for TX, RX, and status completion, with chip-specific workarounds selected by hardware ID and revision.

## Important APIs and Data Structures

The public kernel integration objects are:

- `sky2_driver`, a `struct pci_driver` with `.probe`, `.remove`, `.shutdown`, and PM hooks.
- `sky2_netdev_ops`, two `struct net_device_ops` variants. Port 0 optionally supports netpoll; port 1 omits the netpoll callback.
- `sky2_ethtool_ops`, exposing driver info, WOL, message level, nway reset, register dump, EEPROM VPD access, coalescing, ring sizing, pause settings, LED identify, statistics, and link settings.
- Module parameters: `debug`, `copybreak`, `disable_msi`, and `legacy_pme`.
- `sky2_id_table`, the PCI ID table for SysKonnect, D-Link, and Marvell Yukon-2 devices.

The central runtime structures are defined in the included `sky2.h` and are used throughout this file:

- `struct sky2_hw`: adapter-wide state, including `pdev`, MMIO `regs`, chip ID/revision, feature flags, port count, status ring, NAPI object, watchdog timer, restart work item, MSI wait queue, and per-port `net_device` pointers.
- `struct sky2_port`: per-netdev state such as port index, PHY lock, ring pointers, TX/RX producer and consumer indexes, receive sizing, flow-control mode/status, WOL state, advertised modes, speed/duplex, stats, and hang-check state.
- `struct sky2_tx_le`, `struct sky2_rx_le`, and `struct sky2_status_le`: hardware list elements for transmit commands, receive buffers, and completion/status messages.
- `struct tx_ring_info` and `struct rx_ring_info`: software metadata for mapped DMA buffers and attached `sk_buff` objects.

Important internal APIs include:

- PHY access: `gm_phy_write()`, `__gm_phy_read()`, `gm_phy_read()`.
- Power/reset/init: `sky2_power_on()`, `sky2_power_aux()`, `sky2_init()`, `sky2_reset()`, `sky2_mac_init()`, `sky2_phy_init()`.
- Ring management: `sky2_alloc_buffers()`, `sky2_free_buffers()`, `tx_init()`, `sky2_rx_start()`, `sky2_rx_stop()`, `sky2_rx_clean()`, `sky2_prefetch_init()`, `sky2_put_idx()`.
- Data path: `sky2_xmit_frame()`, `sky2_tx_complete()`, `sky2_receive()`, `sky2_status_intr()`, `sky2_poll()`, `sky2_intr()`.
- Lifecycle: `sky2_open()`, `sky2_close()`, `sky2_probe()`, `sky2_remove()`, `sky2_suspend()`, `sky2_resume()`, `sky2_shutdown()`.

## Control Flow

Probe flow starts in `sky2_probe()`. The function enables the PCI device, validates config-space access, requests BAR regions, sets bus mastering and DMA masks, optionally adjusts big-endian descriptor behavior, allocates `struct sky2_hw`, maps MMIO, calls `sky2_init()` to identify chip features and port count, allocates the coherent status ring, resets hardware through `sky2_reset()`, creates one or two netdevs with `sky2_init_netdev()`, tests/enables MSI when allowed, adds NAPI, registers netdevs, and installs adapter private data.

Open flow starts in `sky2_open()`. It turns carrier off, allocates coherent TX/RX rings and RX skbs, requests IRQ for single-port devices, calls `sky2_hw_up()`, enables per-port interrupt bits, and leaves the interface ready for link interrupts and packet I/O. `sky2_hw_up()` initializes TX software state, applies a dual-port PCI-X split-transaction workaround, initializes MAC/PHY, partitions internal RAM buffers when present, configures the TX queue and prefetch unit, applies VLAN/features, and starts RX.

Transmit flow begins at `sky2_xmit_frame()`. It checks ring availability, DMA-maps the skb head and fragments, emits list elements for upper DMA address changes, TSO/MSS setup, VLAN insertion, checksum offload, packet data, and fragments, marks end-of-packet, advances `tx_prod`, may stop the netdev queue, records BQL completion accounting with `netdev_sent_queue()`, and rings hardware with `sky2_put_idx()`. Completion arrives through status list element `OP_TXINDEXLE`, where `sky2_tx_done()` calls `sky2_tx_complete()` to unmap DMA, free skbs, update queue accounting, update 64-bit stats, and wake the queue if space is available.

Receive flow is driven by the status ring. `sky2_rx_start()` initializes the RX BMU/prefetch unit, optional checksum and RSS setup, submits all RX buffers, programs truncation thresholds, and publishes the RX put index. In `sky2_status_intr()`, `OP_RXSTAT` calls `sky2_receive()`, which validates status/length, either copies small or unaligned packets with `receive_copy()` or swaps in a new mapped skb with `receive_new()`, resubmits the ring entry, and returns an skb for protocol setup and GRO/netif delivery. Separate status opcodes attach VLAN tags, checksum state, and RSS hash before the packet is consumed.

Interrupt flow uses `sky2_intr()` as a thin hard IRQ handler. Reading `B0_Y2_SP_ISRC2` masks interrupts as a side effect, then schedules NAPI. `sky2_poll()` processes hardware errors, PHY interrupts, quick-link interrupts, and status-ring entries until the NAPI budget is consumed. When complete, it calls `napi_complete_done()` and reads `B0_Y2_SP_LISR` to re-enable/clear interrupt state.

Link flow is PHY-driven. `sky2_phy_init()` programs autonegotiation, forced speed/duplex, pause advertisement, chip-specific LED and analog workarounds, and PHY interrupt masks. `sky2_phy_intr()` reads interrupt/status registers, resolves autonegotiation in `sky2_autoneg_done()`, then calls `sky2_link_up()` or `sky2_link_down()` to enable/disable MAC RX/TX, carrier, LED state, and watchdog timing.

Recovery and shutdown flows are explicit. TX timeout schedules `restart_work`, which takes RTNL, calls `sky2_all_down()`, `sky2_reset()`, and `sky2_all_up()`. `sky2_close()` disables interrupts or per-port masks, synchronizes NAPI/IRQ, stops hardware, powers down PHY, completes stuck TX, and frees buffers. Remove unregisters netdevs, shuts down timer/work, masks interrupts, powers auxiliary state, resets hardware, disables MSI, frees coherent status memory, releases PCI resources, unmaps MMIO, and frees `hw`.

## Dependencies

This file depends heavily on kernel networking, PCI, DMA, interrupt, and power-management APIs:

- Networking: `net_device`, NAPI, GRO, skb allocation/frags, VLAN accel tags, RSS hash, netdev feature negotiation, stats64 synchronization, BQL queue accounting, ethtool, MII ioctl, multicast lists, carrier state, RTNL, and netpoll.
- PCI/DMA: PCI ID matching, config-space access, BAR requests, `ioremap`, bus mastering, DMA masks, coherent DMA allocation, streaming DMA map/unmap, MSI enable/test/disable, VPD EEPROM access, PCIe/AER register handling, DMI MSI blacklist, and device wakeup flags.
- Kernel concurrency: spin locks around PHY access, NAPI exclusion, IRQ synchronization, timers, workqueues, wait queues for MSI testing, memory barriers before notifying hardware, and `u64_stats_sync`.
- Hardware definitions from `sky2.h`: all register offsets, bit masks, list element formats, chip IDs/revisions, feature flags, queue addresses, status opcodes, and accessor helpers such as `sky2_read*`, `sky2_write*`, `sky2_pci_read*`, `gma_read16()`, and `gma_write16()`.

## Integration Points

The driver integrates with the PCI core through `module_init()`/`pci_register_driver()` and `sky2_driver`. Device matching is table-driven via `MODULE_DEVICE_TABLE(pci, sky2_id_table)`.

It integrates with the network stack by allocating Ethernet netdevs, assigning `netdev_ops`, attaching `ethtool_ops`, adding NAPI, registering netdevs, advertising hardware features, and delivering received skbs through `netif_receive_skb()` or `napi_gro_receive()`.

It integrates with ethtool through link settings, coalescing timers, ring sizing, pause parameters, LED identify, stats, VPD EEPROM access, WOL configuration, and register dumps. Feature toggles call back into `sky2_set_features()`, which reprograms RX checksum, RSS, and VLAN hardware modes.

It integrates with platform/power paths through `of_get_ethdev_address()` for MAC address discovery, DMI-based MSI blacklist handling, device wakeup settings, suspend/resume PM ops, and PCI shutdown-to-D3hot sequencing.

Debug integration is conditional on `CONFIG_SKY2_DEBUG`: a debugfs directory and netdevice notifier create per-interface ring/status dumps while devices are up.

## Risks

The highest-risk areas are hardware sequencing, DMA ownership, and chip-revision workarounds:

- Descriptor ownership transitions rely on correct list-element ordering and `wmb()` before `PREF_UNIT_PUT_IDX`. A missing barrier or wrong producer index can corrupt TX/RX rings.
- TX mapping unwind and completion must keep `tx_prod`, `tx_cons`, `tx_next`, skb ownership, and DMA unmap metadata consistent across multi-element packets, TSO, VLAN insertion, and fragments.
- RX resubmission must preserve a mapped buffer for every ring entry. Allocation or mapping failures increment drops and resubmit the old entry; changes here can cause DMA into freed memory or RX starvation.
- PHY and MAC initialization has many chip-specific workarounds selected by `chip_id`, `chip_rev`, PMD type, and flags. Simplifying these paths can regress specific Yukon variants.
- Interrupt handling depends on device-specific side effects: reading status registers masks or acknowledges interrupts, and NAPI completion reads `B0_Y2_SP_LISR`. Incorrect ordering can lose interrupts.
- Dual-port devices share status rings, IRQs, and some hardware blocks. The port 0/port 1 masking and reset paths must avoid disrupting a running sibling port.
- Feature interactions are constrained: jumbo frames disable some checksum offloads on Yukon EC-U, RSS may require RX checksum, and VLAN/RSS may be marked broken on specific revisions.
- Suspend/WOL paths intentionally reprogram PHY and power rails. PME, VAUX/VCC switching, `legacy_pme`, and D3 state handling are sensitive to BIOS/platform behavior.

## Test and Build Signals

Build signals include compiling the driver with `CONFIG_SKY2`, with and without `CONFIG_PM_SLEEP`, `CONFIG_NET_POLL_CONTROLLER`, and `CONFIG_SKY2_DEBUG`, because those options select different callbacks and debug paths. A kernel build also verifies that ethtool, netdev, PM, DMA, and PCI APIs still match the driver signatures.

Runtime validation needs supported hardware. Useful smoke tests are PCI probe/remove, single-port and dual-port registration, MSI and INTx interrupt modes, interface open/close, link autonegotiation, RX/TX traffic, checksum offload, TSO, VLAN TX/RX offload, RSS hash reporting, MTU changes including jumbo on gigabit parts, ethtool ring/coalesce changes, multicast/promiscuous modes, stats reporting, suspend/resume, shutdown with WOL, and restart after forced TX timeout or RX hang detection.

Error-path signals should include DMA mapping failure injection if available, IRQ storm/lost-IRQ observation, PHY read/write timeout logging, hardware error interrupt logging, and debugfs ring dumps under `CONFIG_SKY2_DEBUG`. Because many behaviors depend on chip revisions, testing only one Yukon-2 adapter is not enough to validate broad refactors.

