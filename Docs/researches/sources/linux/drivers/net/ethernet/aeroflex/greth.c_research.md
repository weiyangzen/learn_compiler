# Research: sources/linux/drivers/net/ethernet/aeroflex/greth.c

## Purpose
This file implements the platform driver for the Aeroflex Gaisler GRETH Ethernet MAC. It supports 10/100 and gigabit variants, descriptor-ring allocation and cleanup, NAPI RX/TX polling, MDIO/PHY connection, multicast filtering, ethtool register access, module-parameter MAC address handling, and OF platform probe/remove.

## Important APIs/Data Structures
- `struct greth_private`, `struct greth_regs`, and `struct greth_bd` are defined in `greth.h`.
- `greth_netdev_ops` provides open, stop, start_xmit, set_mac_address, validate_addr, and optionally set_rx_mode.
- `greth_ethtool_ops` exposes message level, driver info, register dump, link state, and PHY link settings.
- Module parameters include `greth_debug`, `macaddr`, and `greth_edcl`.
- `greth_of_match` matches platform devices by OF names `"GAISLER_ETHMAC"` and `"01_01d"`.

## Control Flow
Probe allocates a netdev, maps registers from the platform resource, records the IRQ, resets the controller, detects PHY address, gigabit capability, multicast capability, EDCL, and MDIO interrupt capability, initializes MDIO and connects the first PHY, allocates coherent TX/RX descriptor rings, chooses a MAC address from module parameter, OF property, or SPARC IDPROM, programs station address registers, configures features and netdev ops based on hardware capabilities, registers the netdev, and adds NAPI. Open initializes rings, requests IRQ, starts the queue, clears pending interrupts, enables NAPI, IRQs, TX, and RX. TX uses a copy-to-preallocated-buffer path for 10/100 hardware and DMA-mapped skb/fragments for gigabit hardware. IRQ handling disables interrupts and schedules NAPI when RX/TX events are pending and enabled. Poll cleans TX, processes RX, conditionally re-enables TX/RX interrupts, and restarts polling if status bits raced with re-enable. Close disables NAPI/IRQs/TX/RX, stops the queue, frees IRQ, and cleans rings. Remove frees coherent descriptor memory, stops PHY, unregisters MDIO and netdev, unmaps registers, and frees the netdev.

## Dependencies
The driver depends on platform/OF resource handling, SPARC-specific IDPROM fallback when configured, DMA coherent and mapping APIs, NAPI, netdevice/etherdevice APIs, PHYLIB, MDIO bus APIs, CRC32 for multicast hashing, and GRETH register/descriptor constants from `greth.h`.

## Integration Points
Build integration is through `CONFIG_GRETH`. Runtime integration includes platform-driver registration, OF resource mapping, platform IRQs, MDIO bus registration, PHY attach with MII or GMII mode depending on gigabit capability, netdev registration, ethtool callbacks, and NAPI. Hardware integration uses big-endian MMIO access helpers and descriptor control/status words.

## Risks
The driver mutates the global `greth_netdev_ops.ndo_start_xmit` and `.ndo_set_rx_mode` based on probed hardware, which can affect multiple devices with different capabilities. Gigabit TX maps skb fragments and has complex unwind paths on mapping errors. The 10/100 path copies into preallocated buffers and enforces `MAX_FRAME_SIZE`; oversize packets are dropped after stats update. MDIO polling busy-waits with jiffies timeouts, and EDCL autonegotiation waits synchronously during probe. Probe registers the netdev before adding NAPI, while open uses NAPI, so ordering assumptions should be checked carefully. MAC address fallback increments the global module-parameter MAC array after assignment for subsequent devices.

## Test/Build Signals
Build signals include successful SPARC GRETH compilation with PHYLIB and CRC32. Runtime probe signals are reset completion, MDIO bus/PHY discovery, valid MAC programming, feature flags for gigabit hardware, and netdev registration. Traffic tests should cover 10/100 and gigabit TX paths, RX checksum status on gigabit, multicast hash filtering, NAPI interrupt race restart, link speed/duplex changes, EDCL-enabled boot cases, and multi-device probe behavior.
