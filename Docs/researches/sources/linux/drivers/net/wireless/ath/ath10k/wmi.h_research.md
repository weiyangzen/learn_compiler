# Research: sources/linux/drivers/net/wireless/ath/ath10k/wmi.h

## Purpose

`wmi.h` is the ath10k host/firmware Wireless Module Interface contract. It defines the command header, command and event identifiers, firmware service bitmaps, on-wire command/event payload layouts, helper argument structures, and the public WMI function prototypes consumed by the rest of ath10k. The header also carries version-specific variants for main, 10.x, 10.2, and 10.4 firmware so the common driver can translate one internal view into firmware-specific command IDs, service bits, and payload layouts.

## Important APIs and data structures

The top-level wire header is `struct wmi_cmd_hdr`, whose packed little-endian `cmd_id` embeds the WMI command identifier and platform-private bits via `WMI_CMD_HDR_CMD_ID_MASK` and `WMI_CMD_HDR_PLT_PRIV_MASK`. `HTC_PROTOCOL_VERSION` and `WMI_PROTOCOL_VERSION` bind this interface to the HTC transport protocol used below WMI.

Firmware capability discovery is represented by `enum wmi_service` plus version-specific service enums such as `enum wmi_10x_service`, `enum wmi_main_service`, and `enum wmi_10_4_service`. `wmi_service_name()` converts normalized service IDs to diagnostics strings, while `WMI_SERVICE_IS_ENABLED()`, `WMI_EXT_SERVICE_IS_ENABLED()`, and the service-map helpers translate firmware bitmaps into the driver's normalized service map.

`struct wmi_cmd_map` is the command dispatch table used by the implementation to choose the correct firmware command ID for a logical operation. It includes scan, pdev, vdev, peer, management, suspend, beacon-filter, WoW, spectral, stats, offload, GPIO, TDLS, and later 10.4 operations. `enum wmi_cmd_group`, `WMI_CMD_GRP()`, and `WMI_EVT_GRP_START_ID()` define the grouped numeric layout for command and event IDs.

The header defines broad protocol payload families: service-ready and ready events (`struct wmi_service_ready_event`, `struct wmi_10x_service_ready_event`, `struct wmi_ready_event`), init/resource configuration (`struct wmi_resource_config`, `struct wmi_resource_config_10x`, `struct wmi_resource_config_10_2`, `struct wmi_resource_config_10_4`, `struct wmi_init_cmd*`), scanning (`struct wmi_start_scan_common`, `struct wmi_start_scan_arg`, `struct wmi_scan_event`), channel definitions (`struct wmi_channel`, `struct wmi_channel_arg`), vdev and peer lifecycle structures, management TX/RX structures, stats payloads, spectral commands, power-save and keepalive commands, TDLS structures, per-peer TID configuration, and adaptive CCA data.

WoW and network-list-offload definitions used by `wow.c` are concentrated near the end. `enum wmi_wow_wakeup_event`, `wow_wakeup_event()`, `enum wmi_wow_wake_reason`, `wow_reason()`, `struct wmi_wow_ev_arg`, `WOW_MIN_PATTERN_SIZE`, `WOW_MAX_PATTERN_SIZE`, `WOW_MAX_PKT_OFFSET`, `WOW_HDR_LEN`, and `WOW_MAX_REDUCE` describe wake events, wake reasons, and pattern limits. PNO/NLO support uses `WMI_PNO_*` limits, `enum wmi_SSID_bcast_type`, `struct wmi_network_type`, and `struct wmi_pno_scan_req`.

The public function prototypes at the bottom are the integration API: attach/detach, service-ready waits, skb allocation, command send, scan/channel/stat marshaling helpers, and event handlers such as `ath10k_wmi_event_scan()`, `ath10k_wmi_event_mgmt_rx()`, `ath10k_wmi_event_wow_wakeup_host()`, and GTK/BA/key/vdev event handlers.

## Control flow

This header has no runtime control loop of its own, but it defines the control flow that ath10k WMI code follows. Device startup waits for service-ready and unified-ready events, decodes the service bitmap through the version-specific service-map helpers, configures host memory/resource structures, sends `WMI_INIT_CMDID`, and then uses `struct wmi_cmd_map` to select the correct command IDs for the running firmware family.

Normal operation follows command/event pairs. Host code allocates an skb, writes one of the packed command payload structures, wraps it with `struct wmi_cmd_hdr`, and sends it through `ath10k_wmi_cmd_send()` or `ath10k_wmi_cmd_send_nowait()`. Firmware responses are dispatched by event ID into the declared event handlers and decoded into the internal `*_arg` forms where needed.

WoW control flow is explicitly modeled by the WoW command IDs and events: the host configures wake patterns, enables or disables individual wake events, sends WoW enable, later sends host wakeup from sleep, and handles `WMI_WOW_WAKEUP_HOST_EVENTID` with a `struct wmi_wow_ev_arg` wake reason.

## Dependencies

The file includes `<linux/types.h>` and `<linux/ieee80211.h>` and depends on Linux endian annotations, packed layout attributes, bit helpers such as `BIT()` and `GENMASK()`, Ethernet and 802.11 constants, sk_buffs, and ath10k forward declarations. Many structures reference types defined elsewhere in ath10k or the kernel, including `struct ath10k`, `struct ath10k_vif`, firmware stats structures, `struct ieee80211_hdr_3addr`, `struct rfc1042_hdr`, `struct hal_reg_capabilities`, and `struct wlan_host_mem_req`.

Its packed structures are firmware ABI, so the implementation files must preserve endian conversion and alignment expectations when filling or reading them. The header also depends on firmware family selection logic in the WMI implementation because many command IDs and payload layouts are version-specific.

## Integration points

`wow.c` consumes the WoW and PNO constants, wake-event enums, `wow_wakeup_event()`, and `struct wmi_pno_scan_req`. Scan, MAC, peer, spectral, debug, stats, and core code consume the command structures and helper prototypes to marshal operations. The HTC/HIF transport path ultimately carries WMI sk_buffs to firmware, while event handlers feed mac80211, cfg80211, debugfs, DFS, spectral, and recovery logic.

The header also acts as a boundary between normalized ath10k driver state and firmware ABI variance. Adding a command or service requires updating the normalized enum, version-specific enums/maps, command map fields, payload structures, event handlers, and often the WMI operation table in the implementation.

## Risks

The largest risk is ABI drift: almost all on-wire fields are little-endian packed firmware structures, and comments warn that WMI command/event members should be `u32`-based. Introducing native-endian fields, changing order, or using C bitfields would break firmware communication.

Service and command mapping is fragile across firmware lines. Missing `wmi_service_name()` updates, incomplete service-map entries, or unmapped `struct wmi_cmd_map` fields can silently disable features or send unsupported IDs. WoW/PNO limits also have cross-file consequences: changing `WOW_MAX_PATTERN_SIZE`, `WOW_HDR_LEN`, `WOW_MAX_REDUCE`, or PNO limits affects cfg80211 advertisement and pattern conversion in `wow.c`.

Because target firmware is not expected to validate every parameter, host-side verification is security and stability relevant. Size checks, offset checks, endian conversions, and count bounds must remain in the callers and marshaling helpers.

## Test and build signals

Build signals are mostly compile-time: this header must compile for all ath10k firmware families and optional feature combinations. Any change should be validated by building the ath10k driver with WMI users enabled, including `CONFIG_PM` for WoW/PNO coverage and optional debug/spectral/testmode paths when relevant.

Runtime signals include successful service-ready/unified-ready waits, correct decoded service maps, successful WMI command sends, no firmware assertions during init or vdev/peer operations, and expected handling of scan, management, stats, and WoW wake events. For WoW-specific changes, suspend/resume with magic-packet, disconnect, pattern, and network-detect wake sources should be checked because those paths exercise the constants and payloads defined here.
