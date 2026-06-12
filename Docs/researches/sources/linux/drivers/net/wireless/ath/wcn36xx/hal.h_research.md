# Research: sources/linux/drivers/net/wireless/ath/wcn36xx/hal.h

## Purpose

`hal.h` defines the WCN36xx host-to-firmware HAL message ABI. It contains API version constants, message type IDs, feature/configuration IDs, enums, packed request/response/indication structures, rate and channel representations, station/BSS configuration payloads, key/offload/scan/statistics payloads, and fixed limits used by SMD command builders and response parsers.

## Important APIs/Data Structures

- Version and size constants include `WCN36XX_HAL_VER_*`, `WCN36XX_HAL_MAX_ENUM_SIZE`, `WCN36XX_HAL_MSG_TYPE_MAX_ENUM_SIZE`, `WCN36XX_HAL_VERSION_LENGTH`, `WCN36XX_MAX_SCAN_SSIDS`, and `WCN36XX_MAX_SCAN_IE_LEN`.
- `enum wcn36xx_hal_host_msg_type` assigns numeric IDs for all firmware messages, including start/stop, scan, station/BSS config, keys, BA/AMPDU, beacon/probe templates, power-save, WOW, offloads, feature-cap exchange, scan offload, channel list update, and indications.
- Core operating enums include `wcn36xx_hal_sys_mode`, `phy_chan_bond_state`, `sta_rate_mode`, `wcn36xx_hal_bss_type`, `wcn36xx_hal_nw_type`, `ani_ed_type`, `wcn36xx_hal_link_state`, and stats masks.
- Configuration IDs such as `WCN36XX_HAL_CFG_RTS_THRESHOLD` are used by update-config requests.
- Message structures combine `struct wcn36xx_hal_msg_header` with packed payloads. Important families include start/stop, update config, scan/init/start/end/finish, scan offload, channel list update, station config/delete, BSS config/delete, join, link state, key installation/removal, BA sessions, beacon/probe response templates, power-save/offload, WOW, and statistics.
- `struct wcn36xx_hal_supported_rates` and `_v1` encode legacy, HT, and VHT rate capabilities.
- `struct wcn36xx_hal_config_sta_params` and `_v1` encode peer/self station state. `struct wcn36xx_hal_config_bss_params` and `_v1` encode BSS/AP/STA context.
- `__packed` annotations mark structures that must match firmware byte layout.

## Control Flow

This header has no executable control flow. It defines the protocol objects used when higher-level code builds SMD messages and parses responses. The runtime flow is: mac80211 callbacks update driver state, SMD helper functions serialize one of these HAL request structures into the shared control channel, firmware responds with a matching response or indication type, and response processing updates driver-private indices, status, offload state, or mac80211 notifications.

## Dependencies

- Depends on Linux integer types, `ETH_ALEN`, `BIT()`, and packing annotations.
- Shares capability concepts with `firmware.h`, but uses HAL message structures for the actual firmware control protocol.
- Used by SMD implementation code, `main.c`, `pmc.c`, and other driver modules that need enum values or payload definitions.
- Many structures embed other structures from the same header, so layout and ordering are internally coupled.

## Integration Points

- `main.c` uses HAL constants for channel/rate setup, encryption type selection, link state, scan modes, configuration IDs, and stats class selection.
- `pmc.c` uses HAL keep-alive packet type constants through SMD keep-alive requests.
- SMD command builders rely on the packed structures to create firmware requests for start, scan, BSS/STA config, keys, power management, GTK/ARP/IPv6 offload, and scan offload.
- DXE/TX/RX code depends indirectly on HAL station/BSS indices and encryption/DPU information returned in response payloads.
- Platform behavior and firmware revisions are handled by `_v1` variants and size-difference constants such as `WCN36XX_DIFF_STA_PARAMS_V1_NOVHT`.

## Risks

- This is an ABI header. Any enum renumbering, field reordering, packing change, or type-size change can break firmware communication.
- Bitfield structures depend on endian configuration macros. Misconfigured bitfield layout can corrupt frame-control, EDCA, and similar packed fields.
- The header carries multiple hardware/firmware revisions in parallel. Choosing the wrong `_v1` or legacy payload for a device can cause subtle response parsing or firmware rejection failures.
- Fixed limits such as channel arrays, SSID counts, key lengths, and scan IE lengths must match callers' validation. Missing validation can overrun payload buffers before submission.
- Some values are documented with compatibility or TODO comments, indicating areas where host and firmware assumptions have historically diverged.

## Test/Build Signals

- Build signals: successful compilation of all SMD builders/parsers and no packed-structure field-name drift.
- ABI review signals: structure size checks, if present elsewhere, should continue to match firmware expectations after any edit.
- Runtime signals: firmware start response, feature-cap exchange, scan start/complete indications, successful BSS/STA config, key install/remove, BA session setup, suspend/resume offloads, and stats retrieval all validate different sections of this header.
- Hardware validation should include station, AP, scan offload fallback/offload, encryption modes, AMPDU, power-save, and suspend/resume paths.
