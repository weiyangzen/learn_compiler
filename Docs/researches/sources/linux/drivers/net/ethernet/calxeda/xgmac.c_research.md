# Research: sources/linux/drivers/net/ethernet/calxeda/xgmac.c

## Purpose
This file implements the Calxeda Highbank 10G XGMAC platform Ethernet driver. It owns MAC and DMA register programming, descriptor-ring allocation, transmit and receive paths, NAPI interrupt mitigation, ethtool operations, wake-on-LAN power management, and platform probe/remove wiring for `compatible = "calxeda,hb-xgmac"`.

## Important APIs/Data Structures
- `struct xgmac_priv` is the per-netdev state: RX/TX descriptor rings, skb arrays, ring indices, MMIO base, DMA addresses, NAPI state, PMT IRQ, pause settings, WOL flags, and software extra stats.
- `struct xgmac_dma_desc` mirrors the hardware descriptor layout with flags, buffer sizes, buffer addresses, and extended status.
- Register and bit macros cover MAC configuration, frame filtering, flow control, MMC counters, DMA bus/control/status, descriptor ownership, checksum status, and PMT wake events.
- Netdev callbacks are collected in `xgmac_netdev_ops`; ethtool callbacks in `xgmac_ethtool_ops`; platform binding uses `xgmac_driver`.

## Control Flow
- `xgmac_probe()` reserves MMIO, allocates an Ethernet netdev, maps registers, requests the normal and PMT IRQs, discovers filter capacity, enables feature flags, reads the MAC address, adds NAPI, and registers the netdev.
- `xgmac_open()` initializes hardware via `xgmac_hw_init()`, programs the MAC address and pause control, allocates DMA rings, enables the MAC, enables NAPI, starts the TX queue, and unmasks DMA interrupts.
- `xgmac_xmit()` maps the skb head and frags into TX descriptors, sets ownership on the first descriptor last, rings the TX poll register, and stops the netdev queue when descriptor space is low.
- `xgmac_interrupt()` acknowledges DMA status, records abnormal conditions, disables normal interrupts, and schedules NAPI. `xgmac_poll()` reclaims TX descriptors, receives packets up to budget, refills RX descriptors, and re-enables interrupts when complete.
- `xgmac_stop()`, `xgmac_remove()`, suspend, and resume tear down or restore DMA/MAC state and interrupts.

## Dependencies
- Kernel networking APIs: `net_device`, NAPI, skb helpers, netdev feature flags, ethtool, multicast/unicast address lists, and stats64.
- DMA mapping APIs and coherent ring allocation/freeing.
- Platform-device and OF matching APIs for MMIO and IRQ discovery.
- The hardware register contract encoded by the local XGMAC/DMA/MMC/PMT macros.

## Integration Points
- The network stack integrates through `ndo_open`, `ndo_start_xmit`, `ndo_stop`, RX delivery via `netif_receive_skb()`/`napi_gro_receive()`, and stats via `ndo_get_stats64`.
- Userspace observability and configuration integrate through ethtool link, pause, stats, string-set, and wake-on-LAN callbacks.
- Device tree integration is the `calxeda,hb-xgmac` compatible string plus one MMIO resource and two IRQ resources.
- Power management hooks use PMT registers to keep magic-packet or unicast wake support active during suspend.

## Risks
- TX ownership ordering is race-sensitive: the first descriptor is handed to hardware only after all segment descriptors are populated and a write memory barrier is issued.
- RX/TX ring counters assume power-of-two ring sizes and depend on `CIRC_SPACE`/`CIRC_CNT` semantics.
- DMA mapping error unwind in fragmented TX must unmap only descriptors already mapped and must not leave owned descriptors visible to hardware.
- Interrupt masking and NAPI completion must stay paired; re-enabling DMA interrupts too early can race with poll completion.
- `xgmac_change_mtu()` restarts a running interface, so MTU changes exercise full stop/open error handling.

## Test/Build Signals
- Build coverage requires the Calxeda platform driver to compile with networking, DMA mapping, ethtool, and PM sleep support combinations.
- Probe-time signals include successful MMIO mapping, both IRQ requests, valid netdev registration, and correct hardware version logging.
- Runtime signals include packet TX/RX under NAPI, checksum offload toggling through feature changes, multicast/unicast filter programming, stats64 counter reads, WOL configuration, suspend/resume, and TX timeout recovery.
