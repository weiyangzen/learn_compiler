# Research: sources/linux/drivers/net/ethernet/toshiba/ps3_gelic_wireless.h

## Purpose
- Defines the PS3 GELIC wireless/Eurus ABI and private driver state used by `ps3_gelic_wireless.c`.
- Provides command IDs, event bits, packed firmware configuration/result structures, scan/security enums, association state, WEXT private ioctl IDs, and the public hooks called by the core GELIC driver.

## Important APIs/Data Structures
- `enum gelic_lv1_wl_event` lists firmware events such as device ready, scan completed, deauth, beacon lost, connected, WPA connected, and WPA error.
- `enum gelic_eurus_command` lists WLAN commands posted through LV1 net-control: associate, disassociate, scan, get scan, common config, WEP/WPA config, and RSSI.
- Packed `gelic_eurus_common_cfg`, `gelic_eurus_wep_cfg`, `gelic_eurus_wpa_cfg`, `gelic_eurus_scan_info`, and `gelic_eurus_rssi_info` mirror firmware buffers and use big-endian fields.
- `struct gelic_wl_scan_info` wraps firmware scan entries with list membership, validity, Eurus index, timestamp, and derived ESSID/rate lengths.
- `struct gelic_wl_info` is the per-wireless-port state block embedded after `struct gelic_port` in netdev private data.
- `struct gelic_eurus_cmd` represents an in-flight command work item with command code, tag, result size/status, DMA-visible buffer, and completion.

## Control Flow
- The header encodes the firmware command sequence expected by the implementation: set common/security config, start scan/get scan, associate/disassociate, and read RSSI.
- Scan state moves from init to scanning to got-list; association state moves from disconnected to associating to associated.
- Inline helpers `wl_port()` and `port_wl()` translate between wireless private state and the shared GELIC port prefix.

## Dependencies
- Includes Linux Wireless Extensions and `iw_handler` types; implementation also relies on the shared GELIC card/port declarations from `ps3_gelic_net.h`.
- Firmware structures are tightly coupled to PS3 LV1 `GELIC_LV1_POST_WLAN_CMD`, `GET_WLAN_CMD_RESULT`, and `GET_WLAN_EVENT` behavior.
- Uses standard Ethernet/WEXT sizes such as `ETH_ALEN`, `IW_ESSID_MAX_SIZE`, and `IW_ENCODING_TOKEN_MAX`.

## Integration Points
- Public functions `gelic_wl_driver_probe()`, `gelic_wl_driver_remove()`, and `gelic_wl_interrupt()` are invoked by the core GELIC driver under `CONFIG_GELIC_WIRELESS`.
- `GELIC_WL_PRIV_SET_PSK` and `GELIC_WL_PRIV_GET_PSK` reserve private WEXT ioctl command numbers for PSK handling.
- `GELIC_WL_BSS_MAX_ENT` and `GELIC_EURUS_MAX_SCAN` define local cache and firmware scan-result expectations.

## Risks
- All packed Eurus structures must match firmware byte layout; endian or size changes would corrupt command payloads and scan parsing.
- `wl_port()` assumes `struct gelic_wl_info` starts exactly at `gelic_port.priv`, so allocation layout must stay synchronized with `gelic_wl_alloc()`.
- WPA/WPA2 cipher enums encode only the combinations supported by the firmware; adding modes without firmware support would misrepresent capabilities.
- Scan and PSK maximum sizes are ABI-sensitive and should not be changed casually.

## Test/Build Signals
- Build signals include successful compilation of `ps3_gelic_wireless.c` with WEXT types and no struct-size or enum mismatch errors.
- Runtime signals include valid scan result decoding, command result buffers accepted by firmware, stable association state transitions, and correct WEXT events.
- Static review should focus on packed layout, big-endian field usage, and private-data pointer conversions.
