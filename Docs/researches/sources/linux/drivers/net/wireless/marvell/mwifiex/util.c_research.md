# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/util.c

## Purpose
`util.c` provides shared mwifiex utility behavior used across station, uAP, TDLS, debug, management, and bus paths. It formats debug state, sends init/shutdown and firmware dump commands, processes received management frames, delivers data skbs to the kernel, completes synchronous commands, maintains station lists, tracks TDLS command gating, records RX histograms, and allocates DMA-aligned RX buffers.

## Important APIs/Data Structures
Important APIs include `mwifiex_init_shutdown_fw`, `mwifiex_get_debug_info`, `mwifiex_debug_info_to_buffer`, `mwifiex_host_mlme_disconnect`, `mwifiex_process_mgmt_packet`, `mwifiex_recv_packet`, `mwifiex_complete_cmd`, `mwifiex_get_sta_entry`, `mwifiex_is_tdls_chan_switching`, `mwifiex_is_send_cmd_allowed`, `mwifiex_add_sta_entry`, `mwifiex_set_sta_ht_cap`, `mwifiex_del_sta_entry`, `mwifiex_del_all_sta_list`, histogram helpers, `mwifiex_alloc_dma_align_buf`, and `mwifiex_fw_dump_event`. Important structures include `mwifiex_debug_data`, `mwifiex_debug_info`, `mwifiex_private`, `mwifiex_adapter`, `rxpd`, `mwifiex_sta_node`, `mwifiex_histogram_data`, and management/802.11 headers.

## Control Flow
Debug collection copies adapter/private counters and BA/TDLS tables into `mwifiex_debug_info`; formatting walks a static `items` table to emit values and table dumps. Management RX validates masks and packet length, strips firmware headers, handles selected action/auth/deauth/disassoc cases for host MLME, removes address 4, and reports frames through cfg80211. Data RX updates stats, adjusts skb metadata, compensates truesize for USB/PCIe 4K buffers, and calls `netif_rx`. Station-list helpers add, find, and delete peer entries under `sta_list_spinlock`. TDLS command gating checks station node statuses. Histogram helpers update atomic buckets.

## Dependencies
The file includes `decl.h`, `ioctl.h`, `util.h`, `fw.h`, `main.h`, `wmm.h`, and `11n.h`. It depends on cfg80211 management APIs, netdev receive APIs, mwifiex command submission, TDLS helpers, 11n BA table reporting, WMM state, spinlocks, atomics, and skb allocation.

## Integration Points
Station and uAP RX call `mwifiex_recv_packet` and management processing. USB disconnect/coredump uses init/shutdown and firmware dump helpers. Debugfs or diagnostic code uses debug formatting. TDLS and uAP event code share station-list utilities. Command wait paths call `mwifiex_complete_cmd`.

## Risks
Management-frame surgery with `skb_pull` and `memmove` is sensitive to packet lengths and header assumptions. Station-list lookup is documented as needing locking in some contexts but is also called from code paths that may not visibly hold `sta_list_spinlock`, so concurrency assumptions matter. Histogram indexing uses signed SNR/NF offsets and depends on bounded firmware values. The inspected source contains duplicate-looking lines/braces near debug formatting and TDLS station lookup, which is a build risk.

## Test/Build Signals
Validation should cover debug info generation, management RX for action/auth/deauth/disassoc and host-MLME modes, normal data RX delivery, uAP per-station stats, station add/delete/all-delete, TDLS command gating, histogram reset/add, DMA-aligned skb allocation, firmware init/shutdown, and firmware dump command submission. Kernel build should be checked for the apparent duplicated fragments.
