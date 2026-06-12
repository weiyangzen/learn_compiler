# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/sta_ioctl.c

## Purpose
`sta_ioctl.c` is the station-side configuration and control bridge between cfg80211/netdev-facing requests and mwifiex firmware commands. It covers multicast filtering, BSS descriptor construction, association/adhoc startup, host sleep, power save, data rate, transmit power, security IEs/keys, register/EEPROM access, generic IE storage, wake reason, and channel info.

## Important APIs/Data Structures
Key entry points include `mwifiex_request_set_multicast_list`, `mwifiex_fill_new_bss_desc`, `mwifiex_bss_start`, `mwifiex_set_hs_params`, `mwifiex_cancel_hs`, `mwifiex_enable_hs`, `mwifiex_get_bss_info`, `mwifiex_disable_auto_ds`, `mwifiex_drv_get_data_rate`, `mwifiex_set_tx_power`, `mwifiex_drv_set_power`, `mwifiex_set_encode`, `mwifiex_set_gen_ie`, `mwifiex_get_wakeup_reason`, and `mwifiex_get_chan_info`. Important structures are `mwifiex_private`, `mwifiex_adapter`, `mwifiex_bssdescriptor`, `mwifiex_multicast_list`, `mwifiex_ds_hs_cfg`, `mwifiex_power_cfg`, `mwifiex_ds_encrypt_key`, `mwifiex_ds_misc_gen_ie`, `cfg80211_bss`, and `key_params`.

## Control Flow
Multicast updates alter `priv->curr_pkt_filter`, optionally send `HostCmd_CMD_MAC_MULTICAST_ADR`, then synchronize MAC control. BSS start allocates and fills a transient descriptor from cfg80211 BSS data, checks regulatory country IE and network compatibility, then calls station association, adhoc join, or adhoc start depending on `priv->bss_mode`. Host sleep setup stores or sends `HostCmd_CMD_802_11_HS_CFG_ENH`; suspend enable cancels pending commands and waits for `hs_activate_wait_q`. Security flows parse WPA/WAPI/WPS/generic IEs into private buffers and translate WEP/WPA/WAPI keys into `HostCmd_CMD_802_11_KEY_MATERIAL`.

## Dependencies
The file depends on `decl.h`, `ioctl.h`, `util.h`, `fw.h`, `main.h`, `wmm.h`, `11n.h`, and `cfg80211.h`. Runtime dependencies include `mwifiex_send_cmd`, association helpers, 11d/11h logic, cfg80211 BSS lifetime handling, firmware loading for regulatory power tables, and adapter work flags.

## Integration Points
This file is called by cfg80211 operations and PM paths to start connections, change filters, install keys, and enter/exit host sleep. It updates shared adapter/private state consumed by TX/RX paths, command response handlers, firmware command builders, and regulatory/scan logic.

## Risks
Most functions directly mutate shared connection/security/power state before or around firmware commands, so command failure paths can leave partially updated driver state. IE parsing treats some buffers opaquely and relies on caller-provided lengths. The source snapshot contains apparent duplicated or malformed text around `mwifiex_get_bss_info` and `mwifiex_get_ver_ext`, which is a build risk if not an artifact.

## Test/Build Signals
Useful validation signals are successful kernel build of mwifiex, association in station and adhoc modes, WPA/WEP/WAPI key installation, multicast/promiscuous filter changes, suspend/resume host sleep, tx power changes, and register/EEPROM debug operations. Compile diagnostics should be checked closely because this file has visible duplicate declaration/comment fragments in the inspected copy.
