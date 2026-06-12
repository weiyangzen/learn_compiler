# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/ce.c

## Purpose
This file defines Wi-Fi 7 Copy Engine configuration tables for QCN9274, WCN7850, and IPQ5332-class devices. These tables describe host and firmware CE pipes and map HTC services to CE pipe numbers.

## Important APIs and Data Structures
- `ath12k_wifi7_target_ce_config_wlan_qcn9274`, `_wcn7850`, and `_ipq5332` describe firmware CE pipe direction, entry counts, max transfer sizes, and flags.
- `ath12k_wifi7_target_service_to_ce_map_wlan_qcn9274`, `_wcn7850`, and `_ipq5332` map HTC service ids and directions to pipe numbers.
- `ath12k_wifi7_host_ce_config_qcn9274`, `_wcn7850`, and `_ipq5332` define host-side CE attributes and receive callbacks.
- Receive callbacks include `ath12k_htc_rx_completion_handler` for HTC/WMI/control traffic and `ath12k_dp_htt_htc_t2h_msg_handler` for pktlog/HTT style traffic.

## Control Flow
There is no executable control flow. The file is table-driven data consumed during hardware and HIF initialization. The service maps terminate with an all-zero sentinel entry.

## Dependencies
The tables depend on common CE structures from `../ce.h`, core HTC service ids, CE direction and flag constants, endian conversion helpers, and datapath/HTC receive callbacks.

## Integration Points
Chip hardware parameter setup points at these exported arrays to configure target CE pipes and host CE rings. Firmware receives the service-to-pipe table during startup so its HTC endpoints align with host ring setup.

## Risks
Pipe number, direction, or callback mismatches can break WMI, HTT, pktlog, diagnostic, or raw stream traffic. Entry count differences between target and host tables need to match firmware expectations. Some pipes are reserved for MHI, IPA, CV prefetch, or autonomous memcpy; assigning services to reserved pipes would conflict with other subsystems.

## Test and Build Signals
Build validation is simple table linkage. Runtime signals are successful HTC service connection, WMI command/event flow, HTT data path startup, pktlog reception where configured, and no CE ring stalls during boot. Chip-specific smoke tests should cover QCN9274, WCN7850, and IPQ5332/IPQ5424 paths.
