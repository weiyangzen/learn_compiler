# Research: sources/linux/net/mac80211/s1g.c

## Purpose

`s1g.c` implements mac80211 support for 802.11ah/S1G-specific receive/transmit helpers. Its main responsibilities are initializing station rate statistics for S1G peers, recognizing and processing S1G Target Wake Time action frames, translating S1G capability information into mac80211 station capability state, and deciding whether S1G NDP block-ack should be used.

## Important APIs and Data Structures

- `ieee80211_s1g_sta_rate_init(struct sta_info *sta)` marks the station's last TX/RX rate state as S1G so legacy bitrate fields are not reported.
- `ieee80211_s1g_is_twt_setup(struct sk_buff *skb)` detects S1G TWT setup action frames.
- `ieee80211_s1g_rx_twt_action(struct ieee80211_sub_if_data *sdata, struct sk_buff *skb)` handles received S1G TWT setup and teardown actions queued from the RX path.
- `ieee80211_s1g_status_twt_action(struct ieee80211_sub_if_data *sdata, struct sk_buff *skb)` handles TX-status failure processing for TWT setup actions.
- `ieee80211_s1g_cap_to_sta_s1g_cap()` copies an S1G capability element into `struct ieee80211_sta_s1g_cap` and updates aggregation limits.
- `ieee80211_s1g_use_ndp_ba()` decides whether NDP block-ack is allowed for a station.
- Key frame structures are `struct ieee80211_mgmt`, `struct ieee80211_twt_setup`, `struct ieee80211_twt_params`, `struct ieee80211_s1g_cap`, and mac80211 `sta_info`/`link_sta_info` station containers.

## Control Flow

Station setup uses `ieee80211_s1g_sta_rate_init()` to seed `sta->deflink` TX/RX stats with S1G rate markers. Capability import later calls `ieee80211_s1g_cap_to_sta_s1g_cap()`, which zeroes the public S1G capability structure, copies capability and MCS/NSS bytes from the received IE, sets the `s1g` flag, selects the maximum A-MSDU/MPDU length from the S1G maximum MPDU bit, and recalculates station aggregates.

The TWT receive path begins outside this file in RX action handling, which queues accepted S1G TWT setup/teardown frames to the interface worker. `ieee80211_s1g_rx_twt_action()` asserts the wiphy lock, finds the source station with `sta_info_get_bss()`, then dispatches by action code. Setup frames go to `ieee80211_s1g_rx_twt_setup()`: it clears the request bit, rejects broadcast TWT by forcing the setup command to reject, marks TWT Information as unsupported by setting RX disabled, calls `drv_add_twt_setup()` for unicast agreements, and replies with `ieee80211_s1g_send_twt_setup()`. Teardown frames call `drv_twt_teardown_request()` with the flow id carried in the action payload.

TX-status failure processing uses `ieee80211_s1g_status_twt_action()`. It looks up the destination station and sends failed setup frames to `ieee80211_s1g_tx_twt_setup_fail()`, which extracts the flow id from the TWT request type, asks the driver to tear down that agreement, and sends an explicit S1G TWT teardown action back to the peer.

Outbound TWT actions are constructed manually by `ieee80211_s1g_send_twt_setup()` and `ieee80211_s1g_send_twt_teardown()`. Both allocate an SKB with driver headroom, fill an action management frame with category `WLAN_CATEGORY_S1G`, set action-specific payload bytes, mark the frame as unencrypted/status-requested where appropriate, and transmit through `ieee80211_tx_skb()`.

## Dependencies

- Kernel 802.11 definitions from `<linux/ieee80211.h>` and mac80211 public types from `<net/mac80211.h>`.
- Internal mac80211 state and helpers from `ieee80211_i.h`.
- Driver operation wrappers from `driver-ops.h`, specifically TWT setup and teardown callbacks.
- TX path helper `ieee80211_tx_skb()` and station lookup/stat helpers from the surrounding mac80211 subsystem.
- Hardware capability checks such as `SUPPORTS_NDP_BLOCKACK`.

## Integration Points

- `rx.c` recognizes valid S1G TWT action frames and queues them to the interface worker; this file performs the actual TWT action processing.
- Driver TWT operations are reached through `drv_add_twt_setup()` and `drv_twt_teardown_request()`, so this file bridges S1G action frames into hardware/driver agreement management.
- BA handling in `rx.c` calls `ieee80211_s1g_use_ndp_ba()` when sending DELBA for unexpected aggregation under S1G.
- Station capability parsing paths call `ieee80211_s1g_cap_to_sta_s1g_cap()` to update public station capabilities and aggregation sizing.
- TX-status handling can use `ieee80211_s1g_status_twt_action()` to convert failed setup transmissions into teardown requests.

## Risks

- TWT action payload lengths are validated before queuing in `rx.c`; these helpers assume the queued frame layout is sufficient and directly cast action variables.
- Broadcast TWT and TWT Information are explicitly unsupported, so peers expecting those features receive reject/RX-disabled behavior.
- Failure handling sends teardown after failed setup TX; incorrect status routing could tear down the wrong flow id.
- Capability import assumes the S1G capability IE has already been length-validated by the caller.
- NDP BA use depends on both interface S1G mode, hardware support, and peer S1G capability; missing any part correctly disables it.

## Test and Build Signals

- The file has no local KUnit exports or standalone tests, so coverage comes through mac80211 S1G association/capability parsing, RX action handling, driver TWT callbacks, and BA setup/teardown flows.
- Build coverage should include drivers or configs that expose S1G, TWT responder support, and `SUPPORTS_NDP_BLOCKACK`.
- Useful runtime checks include receiving TWT setup/teardown actions from known and unknown STAs, failed TWT setup TX-status paths, capability conversion with both MPDU length variants, and BA behavior with S1G and non-S1G peers.
