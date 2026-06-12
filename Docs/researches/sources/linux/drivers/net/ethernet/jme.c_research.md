# Research: sources/linux/drivers/net/ethernet/jme.c

## Purpose
This file implements the JMicron JMC250/JMC260 PCIe Ethernet driver. It owns PCI probe/remove, MAC/PHY setup, descriptor rings, transmit and receive paths, interrupt moderation, ethtool operations, wake-on-LAN, suspend/resume, and shutdown power handling.

## Important APIs/Data Structures
- `jme_driver` is the PCI driver for JMC250 and JMC260 devices.
- `jme_netdev_ops` exposes open, stop, TX, MTU, MII ioctl, MAC address, multicast, feature, timeout, and optional netpoll callbacks.
- `jme_ethtool_ops` exposes register dumps, coalescing, pause, WOL, EEPROM, message level, autoneg reset, and link settings.
- `struct jme_adapter`, `struct jme_ring`, `struct txdesc`, `struct rxdesc`, and `struct jme_buffer_info` come from `jme.h` and are the core private state, DMA ring, and descriptor contracts.
- Module parameters `force_pseudohp`, `no_pseudohp`, and `no_extplug` control pseudo hot-plug behavior.

## Control Flow
`jme_init_one()` disables selected PCIe link states, enables the PCI device, sets a DMA mask, maps BAR0, initializes `net_device` features, discovers PHY/chip revision, resets the MAC, reloads EEPROM, loads the MAC address, and registers the netdev. `jme_open()` enables NAPI/tasklets, requests MSI or shared INTx, starts interrupts, powers and configures the PHY, calibrates it, and triggers link reset. Link changes are serialized through `jme_link_change_work()`, which tears down old rings, rechecks speed/duplex, allocates RX/TX resources, enables engines, and starts queueing only when carrier is valid.

RX is interrupt or NAPI driven. Interrupt handling calls `jme_intr_msi()`, which acknowledges events, schedules link work, TX cleaning, RX tasklets, or NAPI polling, and updates packet coalescing. `jme_process_receive()` consumes completed RX descriptors, validates descriptor/error status, installs replacement buffers, applies checksum and VLAN metadata, and hands packets to either `netif_rx()` or `netif_receive_skb()`. TX starts in `jme_start_xmit()`, reserves descriptor slots, maps skb data/fragments, sets TSO/checksum/VLAN descriptor flags, kicks queue 0, and stops the queue when descriptor pressure is high. `jme_tx_clean_tasklet()` reclaims completed descriptors, unmaps DMA, updates stats, and wakes the queue.

## Dependencies
- Linux PCI, netdevice, etherdevice, ethtool, MII, VLAN, checksum, delay, spinlock, and DMA mapping APIs.
- `jme.h` for hardware register definitions, descriptor layouts, flags, and adapter state.
- PCI config space and MMIO register access for JMC2x0 MAC, PHY, power-management, SMB/EEPROM, and interrupt control.
- Kernel power-management hooks when `CONFIG_PM_SLEEP` is enabled and optional netpoll hooks when `CONFIG_NET_POLL_CONTROLLER` is enabled.

## Integration Points
- Bound by the PCI device table entries for JMicron JMC250 and JMC260.
- Registers a Linux `net_device` with hardware checksum, scatter-gather, TSO/TSO6, VLAN tag TX/RX, optional high DMA, and jumbo MTU support.
- Integrates with generic MII helpers for PHY ioctls and ethtool link settings.
- Uses ethtool for EEPROM access, interrupt coalescing mode, pause settings, WOL configuration, and register dumps.
- Suspend/resume and shutdown cooperate with WOL and PHY power-save paths.

## Risks
- DMA ring ownership relies on ordering barriers and atomic counters; incorrect descriptor ordering can leak buffers, corrupt packets, or stall queues.
- Link-change work frees and reallocates rings while tasklets/NAPI are active, so serialization via `link_changing` and tasklet disable/enable is critical.
- EEPROM/SMB writes are exposed through ethtool and depend on the `JME_EEPROM_MAGIC` guard.
- Hardware-specific PHY calibration, pseudo hot-plug, and revision workarounds are fragile and may regress particular chip revisions.
- `jme_fix_features()` disables TSO/checksum above MTU 1900, making jumbo behavior dependent on feature renegotiation.

## Test/Build Signals
- Built by the parent Ethernet Makefile when `CONFIG_JME` is enabled.
- Compile coverage should include PCI, ethtool, MII, VLAN, PM sleep, and optional netpoll configurations.
- Runtime signals include probe log identifying JMC250/JMC260, successful MAC address load, link-up/down messages, ethtool register/coalesce/WOL operations, TX timeout recovery, suspend/resume, and RX/TX traffic with checksum/VLAN/TSO enabled.
