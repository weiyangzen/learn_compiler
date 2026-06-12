# Research: sources/linux/drivers/net/ethernet/xilinx/xilinx_emaclite.c

## Purpose
This file is the platform driver for Xilinx Ethernet MAC Lite devices. It exposes a small MMIO Ethernet MAC as a Linux netdev, handles Tx/Rx using programmed I/O into hardware buffers, optionally registers an MDIO bus, connects to an OF PHY, and supports simple ethtool and MII ioctl operations.

## Important APIs and Data Structures
- `struct net_local` is the per-netdev private state, including MMIO base, ping-pong buffer flags, next Tx/Rx buffer offsets, reset lock, deferred Tx skb, PHY node/device, and optional `mii_bus`.
- Register constants describe Tx/Rx buffers, status registers, MDIO registers, interrupt control, and ping-pong buffer offsets.
- `xemaclite_netdev_ops` provides open, close, Tx, set MAC address, timeout, MII ioctl, and optional poll controller hooks.
- `xemaclite_ethtool_ops` exposes driver info, link state, and PHY link settings.
- `xemaclite_mdio_setup()` registers a `mii_bus` when the PHY node belongs to this EmacLite instance.

## Control Flow
`xemaclite_of_probe()` allocates the netdev, obtains IRQ and MMIO resources, reads ping-pong configuration properties, enables an optional clock, loads or generates the MAC address, clears Tx status, programs the MAC address, finds `phy-handle`, attempts MDIO setup, and registers the netdev. `xemaclite_open()` disables interrupts, connects and starts the PHY if present, programs the MAC address, requests the IRQ, enables interrupts, and starts the queue. `xemaclite_send()` writes an skb to the current Tx buffer when free; if both buffers are busy it stops the queue and stores one deferred skb for the interrupt handler. `xemaclite_interrupt()` services Rx-ready and Tx-complete state, while `xemaclite_rx_handler()` copies received data to a new skb and submits it upstream. Close disables interrupts, frees the IRQ, disconnects the PHY, and stops the queue.

## Dependencies
The driver uses platform/OF resources, clocks, MMIO accessors, `net_device`, `etherdevice`, PHYLIB, OF MDIO/OF net helpers, ethtool, interrupts, skbs, and polling helpers. It has endian-dependent MMIO access macros and assumes the MAC Lite hardware's fixed buffer layout and optional ping-pong buffers.

## Integration Points
The OF match table binds several `xlnx,*ethernetlite*` compatibles. The driver can host an MDIO bus or reuse an already registered bus depending on the PHY node's parent resource. It integrates with PHYLIB via `of_phy_connect()`, `phy_start()`, `phy_disconnect()`, and PHY ethtool helpers. Network stack integration is through `register_netdev()`, netdev stats, Tx timeout recovery, and optional netpoll controller support.

## Risks
The data path uses PIO buffer copies and a single deferred skb, so Tx queue state and timeout recovery must remain synchronized under `reset_lock`. `xemaclite_update_address()` busy-waits for MAC programming completion without a timeout. Receive length is inferred from Ethernet/IP/ARP fields and clamped, which can mis-handle unusual frame types. MDIO setup has special parent-resource checks and intentionally no-ops if another instance should own the bus. Multicast is disabled at the netdev flag level.

## Test and Build Signals
Build requires platform, OF, PHY, and netdev APIs; the driver should compile under both endian configurations because MMIO accessors differ. Runtime signals include probe logs, MAC address selection, IRQ allocation, PHY connection, and MDIO registration messages. Useful tests are open/close, ping traffic, forced Tx buffer busy/deferred skb handling, Tx timeout recovery, PHY link changes, MII ioctls, and configurations with/without ping-pong buffers and MDIO child ownership.
