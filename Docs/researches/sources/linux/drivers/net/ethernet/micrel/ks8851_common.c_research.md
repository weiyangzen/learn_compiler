# Research: sources/linux/drivers/net/ethernet/micrel/ks8851_common.c

## Purpose

`ks8851_common.c` implements the shared KS8851 Ethernet driver logic used by multiple physical bus transports. It owns chip reset and power mode control, MAC address discovery/programming, RX packet draining, threaded interrupt handling, netdevice open/stop/ioctl/RX-mode/MAC operations, ethtool support, EEPROM support, MII/MDIO access, suspend/resume, common probe, and common remove.

The file deliberately abstracts bus access through callbacks stored in `struct ks8851_net`. SPI and parallel drivers supply register/FIFO/TX implementations, while this file supplies the networking policy and hardware programming sequence common to both.

## Important APIs and Data Structures

- `ks8851_lock()`, `ks8851_unlock()`, `ks8851_wrreg16()`, and `ks8851_rdreg16()` are small wrappers around transport callbacks in `struct ks8851_net`.
- `ks8851_soft_reset()` toggles `KS_GRR` reset bits for global or QMU reset.
- `ks8851_set_powermode()` updates `KS_PMECR` power mode bits.
- `ks8851_write_mac_addr()`, `ks8851_read_mac_addr()`, and `ks8851_init_mac()` manage MAC address priority: device tree address, EEPROM address if present and valid, otherwise random address.
- `ks8851_rx_pkts()` drains hardware RX frames into a local skb queue using transport `rdfifo`.
- `ks8851_irq()` is the threaded interrupt handler and handles link, TX space, SPI bus error, RX packets, and RX process-stopped events.
- `ks8851_netdev_ops` wires common netdevice operations: open, stop, Ethernet ioctl, start_xmit dispatch, MAC setting, RX mode setting, and address validation.
- `ks8851_ethtool_ops` exposes driver info, message level, link, autoneg reset, EEPROM length/read/write, and link settings.
- `ks8851_probe_common()` and `ks8851_remove_common()` are exported with `EXPORT_SYMBOL_GPL()` for use by bus modules.

## Control Flow

Common probing starts after a bus driver has allocated a netdevice, initialized `struct ks8851_net` callbacks, set an IRQ mask, and assigned `netdev->irq`. `ks8851_probe_common()` requests an optional reset GPIO, enables `vdd-io` and `vdd` regulators, deasserts reset if a GPIO exists, initializes locks and `rxctrl_work`, sets EEPROM and MII helper state, registers an MDIO bus, initializes message logging and the TX queue, attaches ethtool and netdevice ops, sets carrier off and interface type, performs a global soft reset, validates the chip id in `KS_CIDER`, caches `KS_CCR`, checks memory self-test bits, initializes the MAC address, registers the netdevice, and logs revision/MAC/IRQ/EEPROM presence.

Opening the interface in `ks8851_net_open()` requests a low-triggered oneshot threaded IRQ, wakes the chip from soft powerdown, resets the QMU, programs TX and RX controls, configures RX interrupt thresholds, caches and writes `rc_rxqcr`, clears/enables interrupts from `rc_ier`, initializes queued length and TX free-space cache, starts the netif queue, unlocks the chip, and checks link through MII.

Transmit from the network stack enters `ks8851_start_xmit()`, which delegates to the bus-specific `ks->start_xmit()` callback. SPI queues and schedules work; parallel writes synchronously. The common code provides `ks8851_flush_tx_work()` so stop can flush a transport-provided TX worker if present.

Receive is interrupt-driven. `ks8851_irq()` reads and acknowledges `KS_ISR`. On `IRQ_RXI`, it initializes a local queue, calls `ks8851_rx_pkts()` under the chip lock, then after unlocking delivers queued skbs with `netif_rx()` under local bottom-half disable/enable. `ks8851_rx_pkts()` reads the frame count, then for each frame reads status and byte count, sets the RX FIFO pointer, starts DMA/FIFO access with `RXQCR_SDA`, allocates aligned skb space for valid payloads, reads through `ks->rdfifo()`, queues the skb, updates stats, and releases/dequeues the frame with `RXQCR_RRXEF`.

RX filter changes enter `ks8851_set_rx_mode()`. It computes a new `struct ks8851_rxctrl` from interface flags and multicast addresses, including CRC-derived multicast hash bits, compares it against cached state under `statelock`, and schedules `ks8851_rxctrl_work()` if changed. The work disables RXQ; when `IRQ_RXPSI` later arrives, the interrupt handler writes multicast hash registers and new RX control registers.

Stopping the interface disables queueing, masks and acknowledges interrupts, flushes transport TX work and RX-control work, disables RX and TX, sets soft powerdown, frees queued TX skbs, and frees the IRQ.

Removal unregisters the MDIO bus and netdevice, asserts reset if a GPIO exists, and disables both regulators. Suspend/Resume wrap stop/open and netif device detach/attach when the netdevice is running.

## Dependencies

- Linux IRQ, module, netdevice, etherdevice, ethtool, cache alignment, CRC32, MII, GPIO consumer, regulator consumer, Open Firmware MDIO, and Open Firmware net helpers.
- `ks8851.h` supplies all KS8851 register definitions, `struct ks8851_net`, RX-control state, EEPROM state, callback prototypes, and exported function declarations.
- Generic helpers include `of_get_ethdev_address()`, `eth_hw_addr_set()`, `eth_hw_addr_random()`, `request_threaded_irq()`, `generic_mii_ioctl()`, `mii_ethtool_*()`, `mii_check_link()`, `mii_link_ok()`, `mii_nway_restart()`, `eeprom_93cx6_*()`, `mdiobus_*()`, regulators, and GPIO APIs.
- The file depends on bus-specific callbacks for every hardware register and FIFO access, and for transport-specific TX scheduling.

## Integration Points

- Consumed by `ks8851_spi.c` and `ks8851_par.c` through `ks8851_probe_common()`, `ks8851_remove_common()`, and PM ops.
- Integrates with the Linux networking stack through `register_netdev()`, netdevice operations, ethtool operations, MII ioctl support, carrier state, skb delivery, TX/RX statistics, and multicast filter programming.
- Integrates with device tree for MAC address selection and optional reset GPIO.
- Integrates with regulator framework for `vdd-io` and `vdd` supplies.
- Integrates with MDIO by registering a software MII bus that maps supported MII registers to KS8851 registers.
- Integrates with ethtool EEPROM support through the 93CX6 helper and KS8851 EEPROM control register bits.

## Risks

- The IRQ handler performs significant chip work under the bus lock. For SPI the lock is a mutex and the IRQ is threaded, so sleeping bus transactions are allowed; changing IRQ context assumptions would be dangerous.
- RX packet handling reads and trusts hardware status/count fields. The code ignores frames with `rxlen <= 4`, but malformed lengths or FIFO alignment mismatches are transport-sensitive.
- RX filter updates use an asynchronous disable-then-program sequence that relies on `IRQ_RXPSI`. If that interrupt is missed or masked incorrectly, filter changes may remain pending.
- MAC programming wakes the chip and may return it to softdown only when the netdevice is not running. Power-state mistakes can make the first MAC write ineffective, as the file comments note.
- Probe error unwinding spans GPIO, two regulators, MDIO registration, and netdevice registration. Cleanup ordering matters to avoid leaving power or reset in the wrong state.
- EEPROM writes only support one byte at a time and perform 16-bit read/modify/write cycles, so offset handling and magic validation are critical.

## Test and Build Signals

- Build signals include exported GPL symbols `ks8851_probe_common`, `ks8851_remove_common`, and, under `CONFIG_PM_SLEEP`, `ks8851_suspend` and `ks8851_resume`.
- The module metadata is `MODULE_DESCRIPTION("KS8851 Network driver")`, `MODULE_AUTHOR("Ben Dooks <ben@simtec.co.uk>")`, and `MODULE_LICENSE("GPL")`.
- Runtime probe signals include successful regulator enable, optional reset GPIO handling, MDIO bus registration, valid `KS_CIDER` match against `CIDER_ID`, memory self-test messages, and netdevice registration.
- Network tests should cover interface up/down, IRQ-driven RX, transport TX delegation, multicast mode changes, MAC address setting while down, MII ioctl/ethtool link operations, EEPROM read/write when `CCR_EEPROM` is set, and suspend/resume while running.
