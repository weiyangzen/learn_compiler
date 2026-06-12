# Research: sources/linux/drivers/net/wireless/microchip/wilc1000/wlan_if.h

## Purpose
This header defines the firmware-facing WILC configuration vocabulary: BSS modes, security/authentication modes, power-save modes, bus acquire/release policies, scan behavior, management frame indices, WID value types, and the large WID identifier enum used for host/firmware configuration commands.

## Important APIs/Data Structures
Important definitions include `enum bss_types`, `enum bus_acquire`, `enum bus_release`, `enum authtype`, `enum mfptype`, `enum site_survey`, `enum wid_type`, and `struct wid`. The WID enum maps numeric IDs across byte, short, int, string, binary, and miscellaneous firmware configuration items such as channel, SSID, keys, scan, AP station management, P2P/remain-on-channel, MFP, external auth, and firmware information.

## Control Flow
The file has no executable control flow, but its values drive all config frame construction. Callers populate `struct wid` arrays, pass them to `wilc_send_config_pkt()`, and `wlan_cfg.c` uses the high bits of each WID ID to choose serialization and cache parsing behavior.

## Dependencies
It includes Linux netdevice types and the local firmware header `fw.h`. The enum values must match the firmware protocol exactly and are consumed by cfg80211, host interface, and WLAN core code elsewhere in the WILC driver.

## Integration Points
This is the contract between Linux cfg80211 operations and WILC firmware WID commands. Security mapping, scan setup, AP management, join/connect, key programming, and MFP/external authentication all depend on these IDs and constants being stable.

## Risks
The WID enum is protocol data, not ordinary internal names; changing values breaks firmware compatibility. Several constants encode bitwise combinations for security modes, so inconsistent use can silently request the wrong cipher/authentication combination. `struct wid` stores a signed size and signed byte pointer, which can obscure length validation and const-correctness.

## Test/Build Signals
Build signals are mostly cross-file enum availability. Runtime validation should cover representative WIDs from each type class, especially security/key WIDs, scan/join WIDs, AP station WIDs, and response-only WIDs like RSSI, link speed, firmware version, MAC address, and association response.
