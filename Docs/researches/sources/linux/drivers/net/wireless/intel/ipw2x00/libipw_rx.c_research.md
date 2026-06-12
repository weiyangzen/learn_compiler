# Research: sources/linux/drivers/net/wireless/intel/ipw2x00/libipw_rx.c

## Purpose
`libipw_rx.c` implements receive-side 802.11 processing for `libipw`. It handles monitor delivery, spy updates, duplicate drops, host decryption, fragment reassembly, LLC/SNAP decapsulation to Ethernet, scan/beacon/probe parsing, network cache updates, QoS IE parsing, and management-frame dispatch.

## Important APIs/Data Structures
Exported APIs are `libipw_rx()` and `libipw_rx_mgt()`. Important internal helpers include fragment-cache functions, `libipw_rx_frame_decrypt()`, `libipw_rx_frame_decrypt_msdu()`, `libipw_is_eapol_frame()`, `libipw_parse_info_param()`, `libipw_handle_assoc_resp()`, `libipw_network_init()`, `is_same_network()`, `update_network()`, and `libipw_process_probe_response()`. It heavily uses `struct libipw_device`, `struct libipw_network`, `struct libipw_rx_stats`, and `struct libipw_crypt_data`.

## Control Flow
`libipw_rx()` validates frame length, updates iwspy stats, sends monitor-mode frames as raw 802.11, selects a crypto key when host decryption is enabled, drops duplicate sequence controls, extracts Ethernet source/destination according to ToDS/FromDS bits, decrypts protected MPDUs, reassembles fragments through a small cache, verifies MSDU-level crypto such as TKIP MIC, strips hardware-decrypted IV/ICV when requested, converts SNAP or length-encapsulated payloads to Ethernet frames, updates netdev stats, and submits to `netif_rx()`. `libipw_rx_mgt()` switches on management subtype and calls association, beacon, probe, auth, action, and deauth/disassoc handlers. Beacon/probe parsing creates or updates `libipw_network` entries under lock.

## Dependencies
This file depends on `libipw.h`, sk_buff operations, Wireless Extensions spy support, Ethernet helpers, jiffies, 802.11 frame constants, crypto ops registered elsewhere, and driver callbacks stored in `libipw_device`.

## Integration Points
Drivers feed raw 802.11 data frames into `libipw_rx()` and management frames into `libipw_rx_mgt()` with populated RX stats. `libipw_spy_update()` is called when spy monitoring is enabled. Crypto providers are invoked through `crypt->ops`. Scan results are later exposed by `libipw_wx_get_scan()`. Driver callbacks receive parsed management events and updated network records.

## Risks
RX parsing is length-sensitive; information elements such as TIM, quiet, TPC, and channel switch read fixed offsets after only generic IE-length validation, so malformed short IEs can be risky. Duplicate detection uses a single `prev_seq_ctl`, not per transmitter/TID. Fragment cache is small and time-based; reassembly correctness depends on sequence/source/destination matching. Security behavior mixes host and hardware decrypt paths, open WEP exceptions, EAPOL allowance, and IV/ICV stripping, so regression risk is high around protected-frame handling.

## Test/Build Signals
Runtime signals include successful ping/traffic reception, monitor-mode raw delivery, correct WEP/TKIP/CCMP decryption, fragment reassembly, scan list population, association response handling, and stable RX/drop/error counters. Build signals include compilation with `CONFIG_WIRELESS_EXT`, `IW_WIRELESS_SPY`, and `CONFIG_LIBIPW_DEBUG` variants.
