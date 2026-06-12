# Research: sources/linux/drivers/net/ethernet/smsc/epic100.c

## Purpose

`epic100.c` is the PCI Ethernet driver for SMSC 83c170/83c175 EPIC/100 adapters, including SMC EtherPower II and related CardBus devices. It probes PCI devices, maps controller registers, allocates DMA descriptor rings, discovers MII PHYs, handles packet I/O with NAPI, and exposes MII/ethtool controls.

## Important APIs And Data Structures

- `epic_pci_tbl` matches SMSC EPIC/100 and EPIC/C PCI IDs; `epic_driver` registers the PCI and PM hooks.
- `struct epic_chip_info` records chip names and capability flags such as `TYPE2_INTR`, `NO_MII`, and `MII_PWRDWN`.
- `struct epic_private` holds Tx/Rx descriptor rings, skb arrays, DMA addresses, locks, NAPI state, ring indexes, register base, PCI device, chip flags, timer, MII info, multicast filter, and queue state.
- `struct epic_tx_desc` and `struct epic_rx_desc` are host-endian hardware descriptors with status, buffer address, length, and next pointer fields.
- `epic_netdev_ops` implements open/close, start_xmit, timeout, stats, multicast mode, MII ioctl, and address validation.
- `netdev_ethtool_ops` exposes driver info, link settings, NWay reset, link state, message level, and begin/complete power handling around ethtool operations.

## Control Flow

1. `epic_init_one()` enables PCI, validates BAR size, requests regions, allocates the netdev, maps the selected BAR, initializes MII callbacks, allocates coherent Tx/Rx rings, powers the chip enough to read MAC and PHY state, detects MII transceivers, applies module options, installs netdev/ethtool/NAPI callbacks, and registers the device.
2. `epic_open()` resets the chip, enables NAPI, requests the shared IRQ, initializes descriptor rings and Rx skbs, powers/configures the MAC and transceiver, writes the station address, sets duplex/media, starts Rx, enables interrupts, starts the queue, and arms the media timer.
3. `epic_start_xmit()` pads short packets, maps the skb for DMA, writes the next Tx descriptor with ownership last, manages the queue-full threshold, and kicks transmit with `TxQueued`.
4. `epic_interrupt()` acknowledges normal events, schedules NAPI for Tx/Rx work by masking NAPI events, and handles uncommon events such as counter overflow, Tx underrun, and PCI bus errors.
5. `epic_poll()` cleans completed Tx descriptors with `epic_tx()`, receives packets with `epic_rx()`, accounts Rx errors, and re-enables NAPI interrupts after `napi_complete_done()`.
6. `epic_rx()` consumes descriptors no longer owned by hardware, optionally copies small packets, passes good packets through `netif_receive_skb()`, updates stats, and refills Rx buffers.
7. `epic_timer()` periodically calls `check_media()` to adjust duplex based on MII link partner state.
8. `epic_close()`, `epic_remove_one()`, `epic_suspend()`, and `epic_resume()` stop queue/NAPI/timer/IRQs, pause or restart the chip, free DMA mappings, and return the chip to low-power mode when appropriate.

## Dependencies

- Uses PCI, netdevice, NAPI, ethtool, MII, coherent DMA, skbuff, CRC32 multicast hashing, timers, spinlocks, and I/O accessors.
- Uses generic MII helpers through `struct mii_if_info` and `generic_mii_ioctl()`.
- Descriptor byte ordering depends on host endianness; big-endian hosts program descriptor byteswap in `GENCTL`.
- Module parameters `debug`, `options`, `full_duplex`, and `rx_copybreak` tune runtime behavior.

## Integration Points

- The PCI core binds through `module_pci_driver(epic_driver)`.
- The networking core enters through `epic_netdev_ops`, while NAPI integrates interrupt moderation and packet processing.
- Ettool `.begin` and `.complete` temporarily power the chip when users query MII settings while the interface is down.
- MII access uses the controller's `MIICtrl`/`MIIData` registers and works around a read-failure case for PHY 1.
- Multicast/promiscuous mode changes are programmed into `RxCtrl` and multicast filter registers.

## Risks

- The driver relies on legacy magic writes such as repeated `TEST1` programming and chip-specific power sequencing.
- Tx descriptor queue accounting uses a large ring with a smaller active queue limit; incorrect pointer handling can stall or overrun descriptors.
- Rx DMA mapping error handling is incomplete in some refill paths compared with newer drivers.
- The multicast filter path intentionally accepts all multicast because of a noted chip bug, reducing filtering precision.
- PCI bus error recovery pauses and restarts the device from interrupt context, so locking and register ordering are sensitive.

## Test/Build Signals

- Build validation should cover `CONFIG_EPIC100` with PCI, MII, CRC32, NAPI, and PM enabled.
- Probe logs should show chip identity, MAC address, PHY detection or the no-MII fallback, and successful netdev registration.
- Runtime validation should include traffic under NAPI, Tx timeout recovery, Rx copybreak behavior, multicast/promiscuous modes, MII ioctl/ethtool link changes, suspend/resume, and remove while the interface is down and up.
- Hardware coverage should include 83c170 and 83c175 variants because interrupt and PHY power flags differ.
