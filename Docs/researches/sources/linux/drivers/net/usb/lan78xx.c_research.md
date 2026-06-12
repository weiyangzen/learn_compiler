# Research: sources/linux/drivers/net/usb/lan78xx.c

## Purpose
This file implements the Microchip LAN7800/LAN7850/LAN7801 USB Gigabit Ethernet driver. It owns USB probe/disconnect, netdev operations, phylink/MDIO setup, interrupt-domain wiring for PHY interrupts, RX/TX URB pooling, NAPI processing, hardware register initialization, EEPROM/OTP access, wake-on-LAN, suspend/resume, checksum/TSO/VLAN offloads, multicast filtering, and ethtool support.

## Important APIs/Data Structures
The main device object is `struct lan78xx_net`, which ties together the `net_device`, USB device/interface, URB pipes, RX/TX skb pools and queues, NAPI instance, delayed work, interrupt URB, MDIO bus, irq domain data, phylink instance, and statistics state. Per-device private filtering and WoL state lives in `struct lan78xx_priv`, stored in `dev->data[0]`. `struct skb_data` is stored in `skb->cb` for pooled URB buffers and records the URB, owning device, state, payload length, and packet count.

Key entry points are `lan78xx_probe`, `lan78xx_disconnect`, `lan78xx_open`, `lan78xx_stop`, `lan78xx_start_xmit`, `lan78xx_poll`, `lan78xx_suspend`, `lan78xx_resume`, and `lan78xx_reset_resume`. Hardware access is centralized through `lan78xx_read_reg`, `lan78xx_write_reg`, and `lan78xx_update_reg`; nonvolatile helpers include `lan78xx_read_raw_eeprom`, `lan78xx_write_raw_eeprom`, `lan78xx_read_raw_otp`, and `lan78xx_write_raw_otp`. The phylink MAC callbacks are collected in `lan78xx_phylink_mac_ops`, and netdev/ethtool callbacks are exposed through `lan78xx_netdev_ops` and `lan78xx_ethtool_ops`.

## Control Flow
Probe allocates an Ethernet netdev with embedded `struct lan78xx_net`, initializes queues, locks, NAPI, deferred work, timers, and speed-specific URB pool sizes, validates the bulk-in, bulk-out, and interrupt endpoints, then calls `lan78xx_bind`. Binding allocates `struct lan78xx_priv`, enables hardware features, creates the irq domain, resets/configures the chip, and registers the MDIO bus. Probe then prepares the interrupt URB, enables remote wakeup, initializes phylink/PHY or LAN7801 fixed-link fallback, registers the netdev, and configures autosuspend.

Open takes a runtime-PM reference, enables NAPI, marks the device open, submits the interrupt URB, and starts phylink. Phylink link-up configures MAC speed, duplex, pause thresholds, USB U1/U2 policy, submits RX URBs, flushes FIFOs, starts TX/RX hardware, and starts the netdev queue. Link-down stops the queue, stops TX/RX paths, and resets the MAC.

TX starts by timestamping the skb and appending it to `txq_pend`; NAPI later packs pending skbs into reusable URB buffers with LAN78xx TX command words, VLAN tags, checksum flags, and TSO MSS, then submits bulk OUT URBs. RX completion moves filled URB buffers to `rxq_done`; NAPI parses one or more RX command headers from each URB buffer, allocates stack skbs, applies checksum and VLAN offload metadata, and passes packets through GRO. Deferred work clears USB halts, acknowledges PHY interrupts, and periodically refreshes hardware statistics with rollover tracking.

Suspend stops phylink/RX/TX, drains URBs, programs auto-suspend or configured WoL wake filters, and marks the device asleep. Resume flushes TX, resubmits interrupt and deferred URBs, restarts TX/NAPI, clears wake status, and reset-resume reinitializes the chip before normal resume and phylink resume.

## Dependencies
The driver depends on USB core control/bulk/interrupt URB APIs, runtime PM, netdevice, NAPI/GRO, phylink, phylib, MDIO, irqdomain and irqchip helpers, device tree MDIO/MAC/LED helpers, ethtool, VLAN and VXLAN feature checks, checksum/TSO support, timers, workqueues, and register definitions from `lan78xx.h`.

## Integration Points
The USB driver table binds Microchip LAN7800, LAN7850, LAN7801, and AT29M2AF IDs. Netdev operations integrate with the Ethernet stack for open/stop/xmit/MTU/MAC address/VLAN/filter/offload changes. Phylink mediates PHY state, EEE, pause, and link-mode configuration. The MDIO bus exposes the internal or external PHY to phylib, and the irq domain maps the device interrupt endpoint's PHY bit into a Linux IRQ. Ettool integrates register dumps, EEPROM/OTP access, stats, WoL, EEE, pause, link settings, and self-tests.

## Risks
The driver has many asynchronous resources: URB completions, NAPI, delayed work, timers, runtime PM, phylink, and disconnect can overlap, so queue state, `EVENT_*` bits, and lock ordering are critical. URB unlinking intentionally takes an extra URB reference to avoid completion races. RX parsing must validate hardware lengths before copying frames, and TX packing must restore oversized pending skbs to the head of the pending queue. Register writes during suspend/resume and MAC reset depend on the MDIO bus being idle to avoid lockups. EEPROM and OTP access temporarily changes hardware state and has timeout paths that must restore LED muxing. LAN7801 external PHY versus fixed-link fallback changes integration behavior and can hide board-specific timing assumptions.

## Test/Build Signals
Build coverage requires the USB networking, phylink/phylib, MDIO, ethtool, VLAN, and PM paths used by `drivers/net/usb`. Runtime signals include successful USB probe/register_netdev for all IDs, `ip link set up/down`, traffic at 10/100/1000 Mbps, TSO/checksum/VLAN RX/TX validation, multicast/promiscuous filter changes, MTU changes up to 9000, ethtool stats/register/EEPROM/WoL/EEE/pause operations, suspend/resume and reset-resume, PHY interrupt handling, USB halt recovery, disconnect under traffic, and LAN7801 fixed-link fallback.
