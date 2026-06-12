# Research: sources/linux/drivers/net/usb/pegasus.c

## Purpose
This file implements the standalone Pegasus/Pegasus II USB Ethernet driver for many ADMtek/compatible 10/100 adapters. Unlike usbnet minidrivers, it owns netdev allocation, URB allocation/submission, RX tasklet recovery, interrupt polling, MII/EEPROM access, multicast mode, WoL, carrier monitoring, suspend/resume, and module-parameter device extension.

## Important APIs/Data Structures
The central state is `pegasus_t` from `pegasus.h`, containing the USB device/interface, netdev, MII state, feature flags, URBs, RX skb, interrupt buffer, TX staging buffer, cached Ethernet control registers, PHY ID, WoL options, and delayed carrier work. `struct usb_eth_dev` entries are generated from `pegasus.h` and mirrored into `pegasus_ids`.

Important functions include USB register helpers `get_registers`, `set_registers`, `set_register`, MII helpers `read_mii_word` and `write_mii_word`, EEPROM helper `read_eprom_word`, device setup helpers `reset_mac`, `set_ethernet_addr`, `setup_pegasus_II`, and lifecycle callbacks `pegasus_probe`, `pegasus_disconnect`, `pegasus_open`, `pegasus_close`, `pegasus_suspend`, and `pegasus_resume`. Netdev operations are in `pegasus_netdev_ops`, ethtool operations in `ops`, and USB registration is performed by `pegasus_init`/`pegasus_exit`.

## Control Flow
Module init optionally parses the `devid` module parameter to append one custom USB ID, then registers the USB driver. Probe rejects a Belkin Bluetooth blacklist case, validates bulk and interrupt endpoints, allocates the netdev and URBs, initializes tasklet and carrier work, reads the EEPROM interrupt interval, resets the MAC, obtains or randomizes the MAC address, performs Pegasus II setup when flagged, probes the MII PHY, resets WoL, registers the netdev, and schedules periodic carrier checks.

Open allocates an RX skb, writes the current MAC address to the device, submits a bulk IN URB and interrupt URB, enables traffic according to MII link partner abilities, updates carrier, and starts the queue. TX copies each skb into a fixed TX buffer with a two-byte length prefix and USB padding rule, submits the bulk OUT URB, and frees the skb. RX completion validates status bytes and packet length, passes valid frames to `netif_rx`, allocates the next RX skb, and resubmits the URB; failures or low memory schedule `rx_fixup` tasklet retries. Interrupt completion updates TX/RX error counters and resubmits the interrupt URB. Close stops traffic, kills tasklet and URBs, and disconnect cancels work, unregisters the netdev, frees URBs/skbs, and frees the netdev.

## Dependencies
The driver depends on USB control/bulk/interrupt URB APIs, netdevice core, MII and ethtool helpers, skb allocation/copying, tasklets, delayed work on `system_long_wq`, module parameters, capability checks for private MII writes, and the device/vendor tables and constants in `pegasus.h`.

## Integration Points
The generated USB ID table binds many vendor/product combinations listed in `pegasus.h`. The driver registers a normal Ethernet netdev with private MII ioctls and ethtool link/WoL/message-level support. The interrupt URB provides hardware TX/RX error accounting, while delayed work polls MII carrier because some adapters report unreliable interrupt link status.

## Risks
The driver uses one fixed TX URB and one RX URB, so queue control and timeout handling are important. Some stall recovery paths are marked FIXME and only stop the queue or log. RX resubmission and skb allocation recovery run from callbacks/tasklets and can spin under persistent allocation failure. EEPROM writes are compile-time disabled, but interrupt interval handling contains optional EEPROM update code if enabled. The custom `devid` parser modifies global ID arrays at init time and relies on spare sentinel entries. Device-specific GPIO and PHY quirks are keyed by vendor index and can regress particular adapters if changed.

## Test/Build Signals
Build requires USB netdevice, MII, ethtool, tasklet/workqueue, and the generated device table from `pegasus.h`. Runtime tests should cover representative Pegasus and Pegasus II adapters, the Belkin blacklist, open/close cycles, MII link setting changes, carrier polling, multicast/promiscuous transitions, WoL get/set, TX timeout, RX malformed status handling, suspend/resume with active interface, disconnect during traffic, and optional `devid` module parameter binding.
