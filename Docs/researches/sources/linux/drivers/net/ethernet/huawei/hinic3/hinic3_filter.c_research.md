# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_filter.c

## Purpose
Maintains software and hardware synchronization for unicast and multicast MAC filters and receive mode flags. It translates netdev address-list changes into firmware MAC add/delete calls and updates promiscuous/all-multicast mode when filter programming fails or is requested.

## Important APIs/Data Structures
Public APIs are `hinic3_clean_mac_list_filter()` and `hinic3_set_rx_mode_work()`. The main data structure is `struct hinic3_mac_filter`, whose `state` tracks wait/sync/unsync lifecycle. Driver flags such as `HINIC3_MAC_FILTER_CHANGED`, `HINIC3_UPDATE_MAC_FILTER`, and RX mode bits in `rx_mod_state` coordinate deferred work.

## Control Flow
Netdev `.ndo_set_rx_mode` schedules `rx_mode_work`. The worker updates internal filter lists from `netdev->uc` and `netdev->mc`, marks new entries for sync and removed entries for unsync, then `hinic3_mac_filter_sync_all()` stages delete/add lists and calls `hinic3_set_mac()` or `hinic3_del_mac()`. On add failures, it can force promiscuous or all-multicast mode if the device supports those features. Finally it builds an L2NIC RX mode mask and sends it with `hinic3_set_rx_mode()`.

## Dependencies
Depends on Linux netdev address lists, list helpers, atomic allocation for filter updates, `hinic3_nic_dev.h` state definitions, `hinic3_nic_cfg.h` firmware MAC/RX-mode APIs, and `hinic3_hwif.h` for function ID helpers.

## Integration Points
`hinic3_netdev_ops.c` schedules this worker from `.ndo_set_rx_mode`; `hinic3_main.c` initializes the work item and filter lists; `hinic3_sw_uninit()` calls cleanup during NIC removal. MAC operations route through the mailbox-backed L2NIC commands in `hinic3_nic_cfg.c`.

## Risks
Filter synchronization is asynchronous and partially best-effort; add failures may broaden RX acceptance by forcing promisc/allmulti. VF behavior avoids deleting other synced UC MACs in an error path because VFs do not support promiscuous mode. Allocation failures in atomic context can leave filters unsynced until a later update.

## Test/Build Signals
Useful tests include adding/removing many UC/MC addresses, toggling promisc/allmulti, VF MAC-filter failure behavior, and driver unload after synced filters exist. Build signals include state enum compatibility with `hinic3_nic_dev.h`.
