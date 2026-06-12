# Research: sources/linux/drivers/net/wireless/ath/carl9170/mac.c

## Purpose

`mac.c` programs CARL9170 MAC state: timing, rates, QoS/EDCF, base MAC initialization, virtual MAC addresses, multicast filtering, operating mode, beacon timers, key-cache commands, retry limits, and transmit power control values used by control frames.

## Important APIs and data structures

- Channel-dependent timing/rate helpers: `carl9170_set_dyn_sifs_ack()`, `carl9170_set_rts_cts_rate()`, `carl9170_set_slot_time()`, and `carl9170_set_mac_rates()`.
- QoS and base initialization: `carl9170_set_qos()` and `carl9170_init_mac()`.
- Address programming: static `carl9170_set_mac_reg()`, public `carl9170_mod_virtual_mac()`, and `carl9170_update_multicast()`.
- Mode programming: `carl9170_set_operating_mode()` configures CAM mode, encryption mode, sniffer state, RX control, MAC address, and BSSID.
- Beacon and power: `carl9170_set_beacon_timers()`, `carl9170_set_hwretry_limit()`, and `carl9170_set_mac_tpc()`.
- Firmware key commands: `carl9170_upload_key()` and `carl9170_disable_key()`.

## Control flow

Startup calls `carl9170_init_mac()` and `carl9170_set_qos()` from `main.c`. Interface addition/removal calls `carl9170_set_operating_mode()` for the main VIF or `carl9170_mod_virtual_mac()` for slave VIF ACK-table entries. mac80211 config changes call slot-time, rate, beacon, and power helpers as channel, BSS, and power settings change. Key operations build `CARL9170_CMD_EKEY`/`DKEY` payloads and send them to firmware.

`carl9170_set_beacon_timers()` inspects the main VIF and beacon state under RCU, computes global beacon interval and PRETBTT timing, encodes DTIM/AP/IBSS/STA-PS bits, and writes MAC beacon registers. `carl9170_set_mac_tpc()` uses calibrated power arrays populated by `phy.c`, clamps them to mac80211's configured power level, selects one or two TX chains from EEPROM, and writes ACK/RTS/CTS/CFEND/QoS-null TPC registers.

## Dependencies

- Internal headers: `carl9170.h` and `cmd.h`.
- Hardware register and bitfield macros from `hw.h`.
- mac80211/cfg80211 VIF, BSS, channel, and configuration state.
- EEPROM fields and PHY-derived power arrays stored in `struct ar9170`.
- Firmware command ABI from `fwcmd.h` for key operations.

## Integration points

- `main.c` routes mac80211 operations into this file for start, config, filter, BSS changes, key setup, interface changes, and queue configuration.
- `phy.c` calls `carl9170_set_mac_tpc()` during channel setup after recomputing power calibration.
- `debug.c` can trigger `carl9170_mac_reset()` indirectly, while this file provides many register states reported by debugfs.
- TX paths depend on QoS and retry-limit registers programmed here.

## Risks

- Operating mode is constrained by hardware supporting one main MAC mode plus ACK-table slave addresses. Incorrect main/slave transitions can cause wrong BSSID, ACK behavior, or encryption mode.
- Monitor/sniffer handling intentionally avoids promiscuous ACK behavior; changing this can harm nearby traffic.
- Hardware crypto offload is limited by VIF type and multi-network use. `main.c` may force software decryption, and this file must preserve matching encryption bits.
- Beacon timing rejects intervals under 15 TU and derives a global interval by dividing by `ar->beacon_enabled`; callers must keep beacon counts accurate.
- Key-cache index handling uses special group-key slots above 64 and pairwise bitmap slots below 64; mistakes can leak or overwrite keys.

## Test and build signals

- Startup should complete MAC init and QoS register batches without command errors.
- mac80211 operations to test include station/AP/IBSS interface add/remove, channel change, short-slot changes, basic-rate changes, multicast filter updates, beacon enable/disable, and key install/remove for WEP/TKIP/CCMP.
- Runtime signals include successful association, correct beacons, working multicast filtering, TX ACK status, and no WARNs from unsupported VIF types or invalid beacon intervals.
