# Research: sources/linux/drivers/net/ethernet/ti/tlan.c

## Purpose
This file implements the Linux network driver for TI ThunderLAN-based Ethernet adapters, including Compaq Netelligent/NetFlex and Olicom boards. It supports PCI probing through a `pci_driver`, legacy EISA probing, netdev operations, DMA descriptor rings, interrupt handling, PHY/MII management, EEPROM MAC reads, multicast filtering, power management, and ethtool EEPROM reporting.

## Important APIs/Data Structures
- `tlan_driver` is the PCI driver with `.probe = tlan_init_one`, `.remove = tlan_remove_one`, and PM hooks.
- `tlan_netdev_ops` exposes `.ndo_open`, `.ndo_stop`, `.ndo_start_xmit`, `.ndo_tx_timeout`, `.ndo_get_stats`, `.ndo_set_rx_mode`, `.ndo_eth_ioctl`, MAC address validation/set hooks, and optional netpoll support.
- `tlan_ethtool_ops` exposes driver info, link status, EEPROM length, and EEPROM reads.
- `board_info[]` maps board labels, adapter flags, and EEPROM MAC offsets; `tlan_pci_tbl[]` maps PCI IDs to `board_info` entries.
- `struct tlan_priv` from `tlan.h` stores coherent descriptor memory, RX/TX ring pointers, PHY/timer state, adapter settings, and locking.
- `tlan_int_vector[]` maps ThunderLAN interrupt types to subhandlers such as `tlan_handle_tx_eof()`, `tlan_handle_rx_eof()`, and `tlan_handle_status_check()`.
- Module parameters `aui[]`, `duplex[]`, `speed[]`, and `debug` tune board behavior.

## Control Flow
- Module load enters `tlan_probe()`, registers the PCI driver, probes EISA slots, and fails with `-ENODEV` if no device was installed.
- PCI probe calls `tlan_probe1()`, which enables the PCI function, reserves I/O regions, allocates an Ethernet netdev, selects board metadata, sets DMA mask, locates the I/O BAR, initializes private settings and work item, calls `tlan_init()`, and registers the netdev.
- `tlan_init()` allocates coherent memory for RX/TX list descriptors, partitions it into rings, reads the MAC address from EEPROM, corrects Olicom byte order when needed, assigns netdev/ethtool ops, and sets the watchdog timeout.
- `tlan_open()` requests the shared IRQ, initializes timers, and calls `tlan_start()`, which resets rings, clears stats, resets the adapter, and wakes the queue.
- TX flow in `tlan_start_tx()` pads short frames, maps the SKB for DMA, fills the next TX descriptor, starts the TX channel if idle or links the descriptor to the previous tail, and advances the circular tail.
- RX/TX completion flows run from `tlan_handle_interrupt()`. TX EOF unmaps and frees SKBs, updates stats, restarts queued descriptors after EOC, and updates the activity LED. RX EOF allocates a replacement SKB, unmaps the completed frame, passes it to `netif_rx()`, relinks the descriptor at the tail, and restarts RX after EOC.
- Reset and link bring-up are timer driven: `tlan_reset_adapter()` initializes hardware and PHY selection, then a sequence of `tlan_phy_power_down()`, `tlan_phy_power_up()`, `tlan_phy_reset()`, `tlan_phy_start_link()`, `tlan_phy_finish_auto_neg()`, and `tlan_finish_reset()` establishes carrier and starts RX.
- Close/remove paths stop timers, record stats, reset hardware, free IRQ, free descriptor SKBs, unregister devices, release I/O regions, cancel reset work, and free netdevs.

## Dependencies
- Kernel networking APIs: netdev registration, SKB allocation/freeing, `netif_rx()`, carrier/queue control, ethtool, MII ioctl helpers, and netpoll when configured.
- Bus and resource APIs: PCI, EISA probing, I/O port regions, DMA coherent allocation, streaming DMA mapping, PM hooks, and IRQ management.
- Timing/concurrency APIs: timers, workqueues, spinlocks, `jiffies`, delay helpers, and lockdep assertions for internal MII routines.
- Hardware constants and helpers come from `tlan.h`.

## Integration Points
- PCI device matching uses `MODULE_DEVICE_TABLE(pci, tlan_pci_tbl)` for autoloading.
- Userspace interfaces include normal netdev operations, MII ioctls (`SIOCGMIIPHY`, `SIOCGMIIREG`, `SIOCSMIIREG`), ethtool EEPROM reads, and module parameters.
- EISA support keeps a separate `tlan_eisa_devices` list because those devices do not flow through PCI driver removal.
- PHY status integrates with the kernel through `netif_carrier_on/off()` rather than phylib; MII access is bit-banged directly through ThunderLAN SIO bits.

## Risks
- DMA descriptor ownership is manual and split across TX/RX rings; missed unmap/free paths can leak SKBs or leave stale DMA mappings.
- `tlan_reset_lists()` can stop allocating RX SKBs early on memory pressure and still links the descriptor list around the last successfully initialized descriptor; this path is sensitive to partial initialization.
- The driver stores SKB pointers across two 32-bit descriptor buffer fields, so pointer-size handling must remain exactly as implemented.
- PHY bring-up is a timer state machine with board-specific internal/external PHY switching; changes can break AUI, unmanaged PHY, or `TLAN_ADAPTER_USE_INTERN_10` boards.
- Legacy port-I/O and EISA paths make hardware testing difficult; build-only validation is not enough for regressions in probe and IRQ behavior.
- Adapter error handling schedules reset work from interrupt context, so queue state and descriptor cleanup must remain race-safe with close/remove.

## Test/Build Signals
- Build signals include successful compilation with PCI, EISA, PM, MII, and optional netpoll configurations.
- Probe/runtime signals include the banner, installed device count, per-device `irq/io/label/rev` log, successful EEPROM MAC read, and carrier changes after PHY negotiation.
- Functional tests should cover transmit timeout recovery, RX/TX interrupts, multicast/promiscuous modes, MII ioctls, ethtool EEPROM dump, suspend/resume, and module unload after both PCI and EISA probing.
