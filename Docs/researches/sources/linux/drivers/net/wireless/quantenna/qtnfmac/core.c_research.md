# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/core.c

## Purpose
This file is the central qtnfmac core: it attaches the firmware-backed radios, registers wiphy/netdev objects, implements netdev operations, manages scan completion and VIF reset work, dispatches RX packets to the correct netdev, and tears the driver down.

## Important APIs/Data Structures
Important exported APIs are `qtnf_core_attach`, `qtnf_core_detach`, `qtnf_core_get_mac`, `qtnf_core_net_attach`, `qtnf_scan_done`, `qtnf_classify_skb`, `qtnf_wake_all_queues`, `qtnf_get_debugfs_dir`, and VIF/capability cleanup helpers. The main data structures are `qtnf_bus`, `qtnf_wmac`, `qtnf_vif`, `qtnf_mac_info`, `qtnf_hw_info`, Linux `wiphy`, `wireless_dev`, and `net_device`. `qtnf_netdev_ops` binds qtnfmac to the networking stack.

## Control Flow
Attach starts transport and RX, allocates ordered and high-priority workqueues, initializes firmware, checks QLINK major version, reads hardware info, optionally enables metadata TX for hardware bridge offload, attaches each active MAC, and registers a netdevice notifier. Per-MAC attach allocates a wiphy, initializes VIF slots, creates the primary station VIF, asks firmware to add the interface, reads MAC info, initializes bands, registers the wiphy, and attaches a `wlan%d` netdev. TX validates skb/device state, sends EAPOL through a high-priority management-frame work item, and otherwise calls bus data TX. RX classification strips firmware frame metadata and maps MAC/VIF IDs to a netdev.

## Dependencies
The file depends on bus and transport lifecycle functions, `commands.c` for firmware commands, cfg80211 helpers for wiphy/VIF registration, station-list utilities, event work handling, and switchdev metadata marking. It also relies on kernel netdevice, workqueue, debugfs, notifier, RTNL, and cfg80211 locking conventions.

## Integration Points
PCIe bus code calls `qtnf_core_attach` after firmware boot and `qtnf_core_detach` during remove. Data-path bus implementations call `qtnf_classify_skb` for received frames and `qtnf_wake_all_queues` when TX descriptors free up. cfg80211 code owns virtual-interface cleanup and reset details. The netdevice notifier integrates qtnfmac ports with Linux bridges and optional hardware bridge offload.

## Risks
Attach and detach are multi-stage and must unwind wiphy, netdev, workqueue, firmware, and dynamic capability allocations correctly. Netdev TX timeout can schedule VIF reset after repeated stalls. RX classification trusts trailing firmware metadata and drops packets with bad magic or invalid MAC/VIF indexes. Bridge-domain notification must avoid unsupported qtnf-to-qtnf bridge combinations when hardware bridge offload is absent.

## Test/Build Signals
This snapshot shows suspicious duplicate source fragments such as a repeated local declaration in `qtnf_mac_get_free_vif` and a repeated `error_del_vif:` label, which are direct compile blockers if present in the checked source. Build with qtnfmac enabled should catch these immediately. Runtime signals include successful firmware attach, wiphy registration, netdev registration, clean detach, scan timeout/completion behavior, EAPOL high-priority TX, bridge add/remove events, and RX packet classification with valid metadata.
