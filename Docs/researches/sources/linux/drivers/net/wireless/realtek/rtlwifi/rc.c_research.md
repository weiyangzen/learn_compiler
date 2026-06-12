# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rc.c

## Purpose
`rc.c` registers rtlwifi's mac80211 rate-control module `rtl_rc`. The implementation mostly supplies nominal rate metadata to mac80211 while actual hardware/firmware rate adaptation is handled elsewhere.

## Important APIs/Data Structures
- `_rtl_rc_get_highest_rix()` chooses a highest visible rate index from band, wireless mode, RF chain count, VHT bandwidth, and special-data handling.
- `_rtl_rc_rate_set_series()` fills `struct ieee80211_tx_rate` entries with retry count, index, bandwidth, SGI, MCS, and VHT flags.
- `rtl_get_rate()` fills up to four rate attempts for a packet.
- `rtl_tx_status()` starts AMPDU BA sessions when data traffic is eligible.
- `rtl_rate_ops` provides mac80211 `rate_control_ops` callbacks.
- Public registration APIs are `rtl_rate_control_register()` and `rtl_rate_control_unregister()`.

## Control Flow
On `get_rate`, the code inspects frame type, station private wireless mode, RF type, band, HT/VHT support, and special packets. It sets the first rate to the chosen highest index or 1M for special/non-data cases, then fills fallback rates by decrementing the index for normal data.

On TX status, it ignores missing station private state, non-data frames, special data, multicast, broadcast, and EAPOL. For HT QoS data, it checks aggregation state and starts a TX BA session if aggregation is stopped and traffic conditions allow it.

Rate-control allocation returns the global `rtl_priv` for device state and allocates a per-station `struct rtl_rate_priv`, storing it in `rtlpriv->rate_priv`.

## Dependencies
The file depends on `wifi.h`, `base.h`, `rc.h`, mac80211 rate-control APIs, station `drv_priv` being `struct rtl_sta_info`, RF type helpers, special-data detection, TID extraction, and BA session APIs.

## Integration Points
- Driver/module initialization registers `rtl_rc` with mac80211.
- Core TX paths consume the rate metadata placed in `IEEE80211_SKB_CB(skb)->control.rates`.
- Aggregation state interacts with AMPDU callbacks in `core.c` and per-station TID state.

## Risks
- `rtlpriv->rate_priv` is overwritten for each station allocation, so it does not represent a list of all station rate contexts.
- Fallback rate indices are decremented without detailed per-band validation; firmware likely dominates real rate selection, but displayed/status rates can be approximate.
- BA start is gated by link age and scanning state; aggressive or delayed aggregation affects throughput.

## Test/Build Signals
- `ieee80211_rate_control_register(&rtl_rate_ops)` returning zero confirms registration.
- Runtime signals include visible `rtl_rc` selection, successful BA session starts, and no rate-control allocation failures.
