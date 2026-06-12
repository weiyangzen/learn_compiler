# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/core.h

## Purpose
This header defines the central qtnfmac core data model and exported core APIs. It is shared by command, event, cfg80211, bus, debug, and PCIe code.

## Important APIs/Data Structures
The key structures are `qtnf_sta_node`, `qtnf_sta_list`, `qtnf_vif`, `qtnf_mac_info`, `qtnf_wmac`, and `qtnf_hw_info`. `qtnf_vif` binds a cfg80211 `wireless_dev`, MAC/BSSID, VIF index, netdev, parent radio, station list, reset work, high-priority TX workqueue state, and TX timeout counter. `qtnf_wmac` represents one wireless MAC/radio with capability info, VIF array, scan request, regulatory domain, platform device, and lock. `qtnf_hw_info` stores firmware protocol version, MAC bitmap, firmware/hardware versions, chain counts, and hardware capability bitmap. Inline helpers expose qtnf private netdev state and hardware capability checks.

## Control Flow
This header has no runtime control flow, but its declarations define the lifecycle implemented elsewhere: allocate/register wiphy, attach netdevs, initialize or free interface combinations and extended capabilities, complete scans, classify RX skbs, wake queues, and manage netdev up/down state.

## Dependencies
It includes Linux networking, cfg80211, firmware, workqueue, platform, and allocation headers, plus local `qlink.h`, `trans.h`, and `qlink_util.h`. Many users of this header indirectly depend on QLINK protocol constants and conversion helpers.

## Integration Points
`commands.c` reads and fills `qtnf_mac_info` and `qtnf_hw_info`. `core.c` owns allocation, registration, netdev operations, and cleanup of these structures. `event.c` uses `qtnf_wmac`/`qtnf_vif` to deliver firmware events into cfg80211. PCIe data paths use `qtnf_classify_skb` and `qtnf_wake_all_queues`. Debugfs code uses `qtnf_get_debugfs_dir`.

## Risks
This header is a broad dependency surface. Changing structure layout can affect all driver modules, especially assumptions about `iflist[QTNF_MAX_INTF]`, scan locking, work item lifetime, and netdev private storage. The `qtnf_netdev_get_priv` inline assumes netdev private memory holds a `struct qtnf_vif *`; callers must only use it on qtnfmac netdevs.

## Test/Build Signals
Compile all objects in qtnfmac after any edit here because ABI drift will propagate widely. Runtime validation should include multiple MACs, multiple VIFs, scan cancellation, VIF reset work, high-priority TX queueing, and RX metadata classification. Capability bit checks should be exercised for hardware bridge and other optional firmware features.
