# Research: sources/linux/drivers/net/wireless/ti/wlcore/acx.c

## Purpose
Implements common wlcore ACX configuration helpers used by TI WLAN lower drivers. These helpers translate wlcore/mac80211 state and configuration into firmware information-element commands.

## Important APIs and Data Structures
- Exports many `wl1271_acx_*`, `wl12xx_acx_*`, and `wlcore_acx_*` helpers for wake conditions, sleep auth, TX power, feature config, memory map/config, RX lifetime, slot time, multicast table, RX timeouts, RTS, beacon filtering, connection monitoring, SG/coexistence, CCA, DTIM/broadcast behavior, AID, event masks, preamble/CTS, statistics, rate policies, EDCA/TID, fragmentation, TX options, SmartReflex, BET, ARP filtering, PM/keepalive, RSSI/SNR triggers, HT, BA sessions, TSF, PS RX streaming, AP retry limits, in-connection STA, FM coexistence, rate-management, hangover, average RSSI, and RX filters.
- Uses packed payloads declared in `acx.h` and command transport `wl1271_cmd_configure`/`wl1271_cmd_interrogate`.
- Consumes common config trees under `wl->conf`, per-vif state in `struct wl12xx_vif`, and firmware role/link IDs.

## Control Flow
Most functions allocate a zeroed ACX payload, populate role/config/endian fields, send it through firmware configure or interrogate APIs, log failures, free payloads, and return status. Some helpers compose data from arrays or variable-length filters before sending. Statistics and memory-map helpers interrogate firmware into caller-provided buffers.

## Dependencies
- Depends on wlcore command transport, debug logging, role/vif/link state, mac80211 rate/HT/key/filter structures, and common configuration definitions.
- Lower drivers depend on these helpers during init, association, AP setup, power-save setup, filtering, rate control, and diagnostics.

## Integration Points
This file is a central firmware-control layer for wlcore. Chip-specific drivers such as wl18xx reuse the common functions and add family-specific ACX helpers in their own `acx.c`. Boot code uses event mask configuration after firmware startup; init/mac80211 flows use the role, power, rate, and filter helpers.

## Risks
- ACX payloads are firmware ABI-sensitive; struct packing, endian conversion, role IDs, and lengths must be exact.
- Many helpers assume valid role IDs and initialized config; calling them before role creation or after teardown can misconfigure firmware.
- Variable-length RX filter construction must allocate enough room for flexible fields and enforce firmware limits.
- Rate policy and HT/BA helpers must remain aligned with mac80211 capability negotiation to avoid interoperability failures.
- Error paths generally abort caller init flows, so allocation failures and firmware rejections can prevent association or boot.

## Test/Build Signals
- Build validates all payload definitions and helper references across wlcore/lower drivers.
- Runtime signals include successful firmware initialization, association, power-save behavior, beacon filtering, multicast/ARP filters, rate policies, aggregation sessions, debugfs statistics reads, and absence of ACX warning logs.
