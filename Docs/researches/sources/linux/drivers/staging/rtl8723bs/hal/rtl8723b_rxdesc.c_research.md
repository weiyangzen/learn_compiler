# Research: sources/linux/drivers/staging/rtl8723bs/hal/rtl8723b_rxdesc.c

## Purpose
This file post-processes PHY information attached to received frames. Its main job is to update driver-visible RSSI and link-quality rolling statistics from the per-frame `phy_info` data already decoded by the receive path.

## Important APIs and Data Structures
The public API is `rtl8723b_process_phy_info(struct adapter *padapter, void *prframe)`. Internal helpers are `process_rssi()` and `process_link_qual()`. The file uses `union recv_frame`, `struct rx_pkt_attrib`, `struct odm_phy_info` through the embedded `phy_info` field, `struct recv_priv`, and `struct signal_stat` for `signal_strength_data` and `signal_qual_data`.

## Control Flow
`rtl8723b_process_phy_info()` casts the frame pointer to `union recv_frame`, then calls RSSI and link-quality processors. Each processor checks the target `signal_stat`, clears accumulated counters when `update_req` is set, increments the sample count, adds the current `SignalStrength` or `SignalQuality`, and refreshes `avg_val`.

## Dependencies
The file depends on `rtl8723b_hal.h` for adapter, receive-frame, and PHY-info definitions. It assumes earlier receive code has filled `pattrib->phy_info.SignalStrength` and `SignalQuality`, which in this subset is done by `rtl8723bs_recv.c` through `odm_phy_status_query()`.

## Integration Points
`rtl8723bs_recv.c` calls `rtl8723b_process_phy_info()` for packets that match the current BSSID in AP mode, packets to self, and beacons. The updated averages feed the broader receive statistics exposed through `recvpriv`, and station RSSI is also updated by the caller before this helper runs.

## Risks
The average is a simple unbounded arithmetic mean over the current accumulation window, so long windows can respond slowly to signal changes. `process_rssi()` does not explicitly validate pointers, relying on the caller. The file does not distinguish packet types itself; incorrect caller filtering would skew UI signal statistics.

## Test and Build Signals
Build signals are minimal: the file must compile with receive and PHY info definitions from the listed headers. Runtime signals include changing `signal_strength_data.avg_val` and `signal_qual_data.avg_val` after valid PHY-status frames, correct reset behavior when `update_req` is set, and no updates for frames that `rtl8723bs_recv.c` filters out before calling this API.
