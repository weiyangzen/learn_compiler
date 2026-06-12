# Research: sources/linux/drivers/net/ethernet/broadcom/bcmsysport.c

## Purpose
This file implements the Broadcom BCM7xxx SYSTEMPORT Ethernet MAC platform driver. It owns netdevice registration, DMA ring setup, RX/TX fast paths, ethtool support, DSA queue mapping, Wake-on-LAN handling, PHY integration, interrupts, NAPI polling, and suspend/resume for SYSTEMPORT and SYSTEMPORT Lite hardware.

## Important APIs/Data Structures
- `bcm_sysport_probe()` and `bcm_sysport_remove()` are the platform-driver lifecycle entry points.
- `bcm_sysport_netdev_ops` wires Linux networking operations such as open, stop, transmit, feature changes, MAC changes, stats, and queue selection.
- `bcm_sysport_ethtool_ops` exposes driver info, private stats, Wake-on-LAN, coalescing, link settings, and RX NFC rule programming.
- `bcm_sysport_open()` and `bcm_sysport_stop()` allocate and tear down runtime DMA state, IRQs, PHY state, and NAPI operation.
- `bcm_sysport_xmit()`, `bcm_sysport_desc_rx()`, `bcm_sysport_tx_reclaim()`, and `bcm_sysport_poll()` implement packet TX, RX, completion reclamation, and NAPI dispatch.
- `bcm_sysport_tx_ring`, `bcm_sysport_cb`, and `bcm_sysport_priv` from the header are the central state structures used throughout this source file.

## Control Flow
Probe matches the device tree compatible string, selects SYSTEMPORT or SYSTEMPORT Lite parameters, configures DMA masks, allocates a multiqueue Ethernet device, maps MMIO resources, reads PHY and MAC properties, registers optional Wake-on-LAN IRQ support, installs netdevice/ethtool operations, registers a DSA netdevice notifier, and finally registers the netdevice. Opening the interface enables clocks, initializes TX and RX rings, configures RDMA/TDMA, sets checksum and VLAN features, enables the MAC, connects PHY traffic, requests IRQs, enables NAPI, and starts queues. RX and TX interrupts mask their interrupt source and schedule NAPI; NAPI drains RX descriptors and TX completions before re-enabling interrupts. Stop and suspend paths reverse the flow by stopping queues, disabling PHY/MAC/DMA, freeing ring resources, and optionally arming WoL packet matching.

## Dependencies
- Depends on Linux platform, netdevice, ethtool, NAPI, DMA mapping, phylib, fixed PHY, device-tree, clock, DSA, and Broadcom tag helpers.
- Uses register definitions, descriptor layouts, stats structures, and inline MMIO helpers from `bcmsysport.h`.
- Depends on `linux/dsa/brcm.h` and `net/dsa.h` for DSA queue/port encoding and upper-device notifications.
- Depends on `unimac.h` through the header for UniMAC command and MIB register definitions.

## Integration Points
- Binds as platform driver `brcm-systemport` with OF compatibles for `brcm,systemportlite-v1.00`, `brcm,systemport-v1.00`, and `brcm,systemport`.
- Integrates with phylib through PHY mode lookup, fixed-link registration, `phy_ethtool_*` operations, `phy_suspend()`, and `phy_resume()`.
- Integrates with DSA by mapping switch user-port queues to local TX rings and by inserting/handling Broadcom tag related status blocks.
- Integrates with ethtool for stats, coalescing, Wake-on-LAN, message level, link settings, and RX network-flow-classification rules.
- Integrates with power management through `SIMPLE_DEV_PM_OPS` and wakeup-capable device handling.

## Risks
- SYSTEMPORT Lite uses shifted RDMA register layout and TDMA bit positions; regressions in the compatibility helpers can silently program the wrong registers.
- TX status block insertion, VLAN offload, and DSA Broadcom tag handling are tightly coupled and can corrupt checksum or queue selection behavior if headroom or feature bits are wrong.
- RX/TX descriptor ownership, DMA unmapping, and queue wakeup paths are sensitive to ordering and ring index arithmetic.
- Wake-on-LAN mode changes RBUF, RXCHK, MPD, clocks, and IRQ state; suspend/resume errors can leave matching enabled or clocks unbalanced.
- DSA notifier queue mapping assumes a directly attached switch and can become asymmetric when per-port queue counts differ.

## Test/Build Signals
- Build coverage requires the Broadcom SYSTEMPORT driver and its dependencies in the Linux networking tree, including phylib and DSA headers.
- Useful runtime signals include successful platform probe, `register_netdev()` success, IRQ request success, PHY link status changes, and absence of RDMA/TDMA timeout messages.
- Functional checks should cover RX/TX traffic, checksum offload toggles, VLAN tag insertion, DSA queue mapping, ethtool stats/coalescing, MTU changes, suspend/resume, and Wake-on-LAN.
