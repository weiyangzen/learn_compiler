# Research: sources/linux/drivers/staging/rtl8723bs/os_dep/ioctl_cfg80211.c

## Purpose
`ioctl_cfg80211.c` is the rtl8723bs cfg80211 integration layer. It advertises wireless capabilities to the kernel, translates cfg80211 operations into Realtek MLME/security/AP commands, reports scan/connect/disconnect/station events back to cfg80211, and allocates/unregisters the driver's `wiphy` and `wireless_dev`.

## Important APIs/Data Structures
- Static capability tables include `rtw_cipher_suites`, `rtw_rates`, `rtw_2ghz_channels`, `wowlan_stub`, and `rtw_cfg80211_default_mgmt_stypes`.
- `rtw_ieee80211_channel_to_frequency()` maps 2.4 GHz channels to cfg80211 frequencies.
- `rtw_cfg80211_inform_bss()`, `rtw_cfg80211_check_bss()`, `rtw_cfg80211_surveydone_event_callback()`, and `rtw_cfg80211_indicate_scan_done()` manage cfg80211 scan/BSS reporting.
- Connection notification helpers are `rtw_cfg80211_ibss_indicate_connect()`, `rtw_cfg80211_indicate_connect()`, and `rtw_cfg80211_indicate_disconnect()`.
- Key and security helpers include `cfg80211_rtw_add_key()`, `rtw_cfg80211_set_encryption()`, `rtw_cfg80211_ap_set_encryption()`, `rtw_cfg80211_set_wpa_ie()`, and cipher/auth/key-management translators.
- Operation callbacks cover scan, connect, disconnect, IBSS join/leave, AP start/change/stop, station add/delete/dump, monitor interface add/delete, channel query, power management, PMKSA, and management frame TX.
- `rtw_wdev_alloc()`, `rtw_wdev_free()`, and `rtw_wdev_unregister()` own cfg80211 object lifetime.

## Control Flow
During device setup, `rtw_wdev_alloc()` creates a `wiphy`, stores the adapter in `wiphy_priv`, preinitializes bands/ciphers/interface modes, initializes regulatory handling, registers the `wiphy`, and creates the station-mode `wireless_dev`. When the netdevice opens, `rtw_cfg80211_init_wiphy()` fills HT capability and permanent MAC data.

Cfg80211 callbacks enter through `rtw_cfg80211_ops`. Scan requests store the request under `scan_req_lock`, wake the device, translate SSIDs/channels into Realtek survey inputs, and later complete via scan-done helpers. Connect and IBSS join validate SSIDs, reset security state, parse WPA/WPA2/WPS IEs, set auth/cipher fields, and invoke Realtek join commands. Key callbacks translate cfg80211 ciphers into legacy `ieee_param` records for STA/AP key programming. AP callbacks parse beacon head/tail data and update hidden SSID/SSID state. Management TX builds Realtek management xmit frames, optionally switches channel, and retries send attempts.

## Dependencies
This file depends on Linux cfg80211/netdevice APIs and rtl8723bs internals from `drv_types.h` and `rtw_wifi_regd.h`. It calls many driver subsystems: MLME state helpers, security key programming, AP station management, scan control, power-save denial/wakeup, transmit frame allocation, beacon parsing, channel control, and regulatory initialization.

## Integration Points
`sdio_intf.c` calls `rtw_wdev_alloc()` during interface initialization, and `os_intfs.c` calls `rtw_cfg80211_init_wiphy()` during netdevice open. MLME/event paths call the exported indication helpers to notify cfg80211. `wifi_regd.c` calls back through `rtw_ieee80211_channel_to_frequency()` when applying channel flags. Monitor interface transmit feeds converted data frames back into `_rtw_xmit_entry()`.

## Risks
- The file is a compatibility boundary; cfg80211 callback signatures and fields can change across kernel versions.
- Several paths manually compute IE offsets and lengths from association/beacon buffers; malformed lengths can corrupt notifications if not guarded by callers.
- Security handling translates modern cfg80211 requests into older Realtek `ieee_param` flows, leaving risk around pairwise/group key distinction, TKIP MIC offsets, and BIP key indices.
- Scan request state is protected by a spinlock, but scan completion can be triggered from several error and teardown paths.
- Monitor interface support is narrow and only allocates one monitor netdevice.

## Test/Build Signals
- Build `CONFIG_RTL8723BS` against the target kernel headers to catch cfg80211 API drift.
- Runtime tests should cover scan cancellation, normal scan completion, WPA2-PSK connect, WEP shared-key connect, disconnect before association, IBSS join/leave, AP start with beacon updates, station removal, and management frame TX.
- Regulatory tests should verify only allowed channel-plan channels are enabled in the registered `wiphy`.
- Suspend/remove tests should ensure pending scan requests and monitor netdevices are unregistered without warnings.
