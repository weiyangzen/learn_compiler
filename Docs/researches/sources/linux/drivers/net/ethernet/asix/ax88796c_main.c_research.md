# Research: sources/linux/drivers/net/ethernet/asix/ax88796c_main.c

## Purpose
This file is the main Linux netdev and SPI driver for the ASIX AX88796C Fast Ethernet controller. It handles probe/remove, reset and EEPROM/MAC setup, PHY connection, TX/RX packet movement over SPI, interrupt deferral, link changes, checksum offload, stats, and module registration.

## Important APIs/Data Structures
- `struct ax88796c_device` stores SPI, netdev, PHY/MDIO, worker, queue, stats, link, flow-control, and feature state.
- `ax88796c_netdev_ops` provides open, stop, start_xmit, stats, ioctl, MAC address, and feature hooks.
- `ax88796c_spi_driver` binds SPI/OF IDs and owns probe/remove.
- TX/RX protocol structures from `ax88796c_main.h` are filled by `ax88796c_proc_tx_hdr()` and parsed by `ax88796c_rx_fixup()`.
- `EVENT_INTR`, `EVENT_TX`, and `EVENT_SET_MULTI` drive deferred worker actions.

## Control Flow
Module init parses the inaccessible-register bitmap and registers the SPI driver. Probe allocates a managed Ethernet device, per-CPU stats, an MDIO bus, resets the device through GPIO and soft reset, checks chip revision, reloads EEPROM, loads or generates the MAC address, disables power saving, initializes work and TX queue state, connects the fixed PHY ID, and registers the netdev. Open requests the IRQ, resets the chip, configures MAC address/checksums/RX/TX/LED/interrupts, configures PHY pause support, starts PHY and TX queue. TX queues skbs in `ndo_start_xmit`, stops the queue at a high watermark, and schedules a worker; the worker serializes SPI access, checks TX free pages, prepends SPI/TX headers, writes the packet to TXQ, updates stats, and wakes the queue below a low watermark. IRQs disable the interrupt line and schedule the worker, which masks MAC interrupts, drains RX packets, handles link/TX events, unmasks interrupts, and re-enables the IRQ. Close stops PHY/queue, clears events, masks interrupts, purges TX, resets the device, cancels work, and frees IRQ.

## Dependencies
The file depends on Linux SPI, netdevice, PHYLIB/MDIO, OF MAC address helpers, GPIO descriptors, per-CPU u64 stats, skbuff APIs, workqueues, and local headers `ax88796c_main.h`/`ax88796c_ioctl.h` plus SPI helpers from `ax88796c_spi.c`.

## Integration Points
Kconfig/Makefile build this file into the `ax88796c` driver. It registers an SPI driver for `"asix,ax88796c"` and `"ax88796c"`, creates an MDIO bus with `ax88796c_mdio_read/write`, installs `ax88796c_ethtool_ops`, and connects to the PHY using `PHY_INTERFACE_MODE_MII`.

## Risks
SPI access can sleep, so correctness depends on all hardware operations using the worker or `spi_lock` in sleepable contexts. TX drops can occur when free page checks fail or head expansion fails. The link setup has a suspicious duplex case that sets `MACCR_SPEED_100` for full duplex, making MAC mode changes worth auditing. Probe calls `ax88796c_hard_reset()` but does not check its return value. RX error paths rely on bridge reinitialization after idle failures.

## Test/Build Signals
Build signals include successful composite module linkage and no missing power-helper definitions. Runtime signals include SPI probe, MDIO registration, PHY attach, netdev registration, successful `ip link set up`, interrupt-driven RX/TX, ethtool private flag behavior, and stable stats from `ndo_get_stats64`.
