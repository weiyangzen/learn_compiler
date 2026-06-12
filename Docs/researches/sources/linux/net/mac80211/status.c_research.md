# Research: sources/linux/net/mac80211/status.c

## Purpose
`status.c` handles transmit completion/status reporting from drivers into mac80211. It updates station retry/ACK/loss/rate/airtime state, reports ACK cookies to cfg80211 or socket destructors, handles filtered frames for power-save stations, creates TX radiotap frames for monitor interfaces, and frees or queues completed SKBs.

## Important APIs/data structures
- Public driver-facing APIs: `ieee80211_tx_status_irqsafe()`, `ieee80211_tx_status_skb()`, `ieee80211_tx_status_ext()`, `ieee80211_tx_rate_update()`, `ieee80211_report_low_ack()`, `ieee80211_free_txskb()`, and `ieee80211_purge_tx_queue()`.
- Core internal flow: `__ieee80211_tx_status()` performs per-SKB status processing when an 802.11 frame is available.
- `ieee80211_handle_filtered_frame()` reparents TX-filtered frames into station filtered queues or retries/drops them.
- `ieee80211_report_ack_skb()` resolves ack-status IDR entries and reports management/control-port/probe ACK results to cfg80211 or `skb_complete_wifi_ack()`.
- Radiotap helpers `ieee80211_tx_radiotap_len()`, `ieee80211_add_tx_radiotap_header()`, and `ieee80211_tx_monitor()` format TX status for monitor interfaces.
- BAR helpers track failed BAR SSNs and resend after subsequent ACKed unicast traffic.

## Control flow
IRQ-safe status enqueues SKBs onto reliable or unreliable local status queues, caps unreliable backlog, and schedules the tasklet. Normal status enters through `ieee80211_tx_status_skb()` or `ieee80211_tx_status_ext()`. The extended path derives retry counts/rate index, updates pending airtime, updates per-station retry/loss/ACK signal stats, notifies rate control and mesh metrics, and either delegates frame-specific processing to `__ieee80211_tx_status()` or frees the SKB for hardware-encap/no-SKB cases.

`__ieee80211_tx_status()` handles EOSP, mesh PS triggers, AMPDU no-BACK BARs, failed BAR retry state, TX-filtered frames, MSDU retry/failure stats, ACKed-frame callbacks, SNMP counters, dynamic power-save nullfunc ACKs, ACK cookie/status callbacks, monitor delivery, free-list insertion, or final free. Filtered frames are sanitized for retransmission, stripped of MoreData/EOSP, put into `sta->tx_filtered[ac]` if the station is asleep and space is available, retried once if awake, or dropped.

## Dependencies
The file depends on `ieee80211_i.h`, `rate.h`, `mesh.h`, `led.h`, `wme.h`, Linux SKB/etherdevice/export helpers, radiotap definitions, cfg80211 TX status APIs, station lookup/stat fields from `sta_info.h`, and driver capability flags such as `REPORTS_TX_ACK_STATUS`, `HAS_RATE_CONTROL`, and `REPORTS_LOW_ACK`.

## Integration points
Drivers call the exported TX status APIs after transmit completion. Station code receives status updates in `sta->deflink.status_stats`, pending airtime callbacks, filtered PS queues, and BAR state. cfg80211 receives management TX status, control-port TX status, probe status, and CQM packet-loss notifications. Monitor interfaces receive cloned radiotap TX frames. TDLS teardown uses status feedback to resend teardown frames via the AP if direct teardown was not ACKed.

## Risks
Status processing is sensitive to SKB ownership: some paths consume, clone, enqueue, or free the SKB, and filtered-frame handling returns early after taking ownership. Retry accounting differs for AMPDU frames without detailed status. Filtered-frame race handling depends on driver ordering between RX PS transitions and TX status. ACK signal EWMA stores negative values internally and must only be used when valid. Monitor radiotap generation assumes sufficient headroom. Lost-packet CQM thresholds differ for TDLS peers and can be bypassed by drivers advertising low-ACK reporting.

## Test/build signals
This file is compiled into mac80211 and exports driver API symbols. The listed tests do not directly unit-test TX status, but TDLS code depends on the teardown status path, and station reports expose stats populated here. Runtime driver TX completion tests, monitor captures, cfg80211 ACK-cookie tests, and power-save scenarios are the main behavioral signals.
