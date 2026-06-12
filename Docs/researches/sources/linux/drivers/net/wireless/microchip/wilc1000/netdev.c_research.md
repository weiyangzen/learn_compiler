# Research: sources/linux/drivers/net/wireless/microchip/wilc1000/netdev.c

## Purpose
This file implements WILC1000 netdevice lifecycle and data path support. It handles IRQ setup, firmware loading/start/configuration, TX queue thread management, netdev open/close/xmit/stats/MAC/multicast operations, RX delivery to Linux networking, management RX dispatch, VIF creation, and global cleanup.

## Important APIs/data structures
- Netdev ops are `mac_init_fn`, `wilc_mac_open()`, `wilc_mac_close()`, `wilc_mac_xmit()`, `mac_stats()`, `wilc_set_mac_addr()`, and `wilc_set_multicast_list()`.
- Public APIs include `wilc_mac_indicate()`, `wilc_wlan_set_bssid()`, `wilc_frmw_to_host()`, `wilc_wfi_mgmt_rx()`, `wilc_netdev_cleanup()`, and `wilc_netdev_ifc_init()`.
- Firmware constants select WILC1000/WILC3000 firmware names by API version.
- TX flow uses `struct tx_complete_data`, WILC TX queues, `txq_thread`, and queue thresholds from `netdev.h`.

## Control flow
Opening a netdev initializes HIF state, initializes WLAN hardware if not already initialized, starts the TX queue thread, configures IRQ or bus interrupts, requests and downloads firmware, starts firmware, reads firmware version, sends default firmware configuration, programs operation mode and MAC address, replays management frame registrations, wakes the queue, and marks the VIF open.

Transmit allocates completion context, records stats, queues the packet through `wilc_wlan_txq_add_net_pkt()`, and stops all opened netdev queues if the queue count exceeds the upper threshold. The TX thread waits on `txq_event`, drains queued packets through `wilc_wlan_handle_txq()`, wakes queues below the lower threshold, and backs off briefly on VMM-entry-full retry. Close disconnects, deinitializes HIF state, and when the last interface closes, stops firmware, IRQs, thread, and WLAN resources.

RX from firmware resolves the target netdev by comparing 802.11 addresses against VIF BSSIDs, allocates an skb, converts protocol with `eth_type_trans()`, updates stats, and calls `netif_rx()`. Management RX dispatches registered auth/P2P frames and monitor copies to cfg80211/monitor paths.

## Dependencies
The file depends on Linux IRQ, kthread, firmware, netdevice, and inetdevice APIs plus local `cfg80211.h`, `wlan_cfg.h`, HIF functions, WILC WLAN core functions, and bus-provided `hif_func` operations.

## Integration points
Bus drivers call common cfg80211 init and VIF creation, then netdev open starts firmware/hardware. `cfg80211.c` creates additional VIFs through `wilc_netdev_ifc_init()`. `hif.c` provides host-interface commands and event handling. `mon.c` receives management-frame monitor copies.

## Risks
Lifecycle ordering is complex: firmware, IRQs, TX thread, HIF timers, workqueue, and netdev unregister must shut down in the right order. Queue flow control stops all open interfaces, so wake logic must run reliably. MAC address duplication checks issue firmware reads under SRCU and can fail if interfaces are not fully initialized. RX interface selection depends on BSSID state and may drop frames when BSSID is unset.

## Test/build signals
Runtime signals include successful firmware request/download/start, `sync_event` completion from `wilc_mac_indicate()`, default firmware config success, data TX/RX, multicast filter programming, clean open/close across one or two VIFs, and module firmware declarations for both WILC1000 and WILC3000 images.
