# Research: sources/linux/drivers/net/ethernet/actions/owl-emac.c

## Purpose
This file implements the platform driver for the Actions Semi Owl Ethernet MAC. It manages MMIO registers, clocks, reset control, DMA descriptor rings, NAPI receive/transmit completion, MDIO/PHY connection, multicast setup frames, suspend/resume, and netdevice registration.

## Important APIs/Data Structures
- `struct owl_emac_priv`, `struct owl_emac_ring`, and `struct owl_emac_ring_desc` are defined in `owl-emac.h` and carry device state, DMA rings, PHY state, NAPI state, and locking.
- `owl_emac_netdev_ops` implements open, stop, start_xmit, set_rx_mode, set_mac_address, ioctl, tx_timeout, and stats.
- `owl_emac_ethtool_ops` exposes driver info, link state, PHY link settings, and message level.
- `owl_emac_mdio_read`, `owl_emac_mdio_write`, and `owl_emac_mdio_init` implement a child MDIO bus backed by MAC CSR10.
- `owl_emac_probe` is the platform probe path; `owl_emac_driver` binds to `compatible = "actions,owl-emac"`.

## Control Flow
Probe allocates an Ethernet netdev, reads the PHY mode, sets a 32-bit DMA mask, allocates RX/TX descriptor rings, maps MMIO, requests the IRQ, enables clocks, sets the RMII/SMII clock rate, obtains reset control, assigns a MAC address, resets the hardware, enables MDIO clocking, registers the MDIO bus, connects the PHY, initializes reset work, configures netdev and NAPI callbacks, and registers the netdev. Open calls `owl_emac_enable`, which stops DMA, disables/clears IRQs, prepares TX/RX rings, software-resets and programs the MAC, writes the MAC address, transmits a setup frame, enables NAPI and IRQs, starts DMA and PHY, and starts the queue. TX maps the skb, fills one descriptor, gives ownership to hardware, resumes TX DMA, and stops the queue as a hardware-bug workaround. IRQ handling disables IRQs and schedules NAPI; `owl_emac_poll` clears interrupt causes, completes TX, processes RX, resumes RX on unavailable-buffer interrupts, re-enables IRQs when complete, and schedules a reset work item after repeated internal MAC errors. Stop disables DMA/IRQs/NAPI/PHY and unprepares rings.

## Dependencies
The driver depends on platform-device and OF matching, clock and reset frameworks, DMA mapping/coherent allocation, NAPI, netdevice and ethtool APIs, PHYLIB, MDIO bus registration, and register definitions in `owl-emac.h`. It expects a device-tree MDIO child node and a PHY described by the platform firmware.

## Integration Points
Build integration is via `CONFIG_OWL_EMAC` in `actions/Kconfig` and `actions/Makefile`. Runtime integration includes OF compatible matching, `devm_platform_ioremap_resource`, `devm_request_irq`, `devm_of_mdiobus_register`, `of_phy_get_and_connect`, `devm_register_netdev`, and PM hooks through `SIMPLE_DEV_PM_OPS`. The net stack interacts through the registered netdev, NAPI poller, PHY callbacks, and ethtool operations.

## Risks
TX is deliberately limited to one frame at a time because of a documented MAC freeze bug, so throughput and queue behavior are sensitive to TX completion. A second workaround forcibly clears a stale TX descriptor OWN bit when the ring is full; descriptor ownership bugs here can corrupt accounting or free the wrong skb. The code uses a single spinlock for ring access across TX, RX, and completion paths, so lock ordering with NAPI and IRQ disable paths matters. MDIO, reset, and clock programming rely on vendor-specific timings and register sequences. Suspend disables the IRQ before checking `netif_running`, so resume must reliably re-enable it. Device-tree omissions for PHY mode, MDIO child, clocks, reset, or PHY connection fail probe.

## Test/Build Signals
Build signals include successful compilation with `CONFIG_OWL_EMAC` and availability of PHYLIB, OF, reset, clock, and DMA APIs. Runtime probe signals are a registered netdev, successful MDIO bus registration, PHY attach logs when link messages are enabled, and no "failed to soft reset MAC core" errors. Traffic tests should exercise TX queue wakeup, RX NAPI budget handling, multicast/promiscuous mode setup frames, tx timeout reset work, and suspend/resume around an active interface.
