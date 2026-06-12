# Research: sources/linux/drivers/net/wireless/rsi/rsi_91x_mgmt.c

## Purpose
`rsi_91x_mgmt.c` builds and handles firmware management frames for the RSI 91x WLAN path. It initializes device defaults, advances firmware startup state, sends VAP, peer, key, radio, scan, power, antenna, WoWLAN, and filter commands, and converts received firmware indications into mac80211-visible events.

## Important APIs/data structures
- Boot parameter templates for 20 MHz and 40 MHz variants configure PLL, AFE PLL, switch clock, and boot mode values for 9113/9116 devices.
- Initialization helpers include `rsi_set_default_parameters()`, `init_bgscan_params()`, `rsi_set_contention_vals()`, `rsi_load_radio_caps()`, `rsi_program_bb_rf()`, `rsi_send_common_dev_params()`, `rsi_load_bootup_params()`, `rsi_load_9116_bootup_params()`, `rsi_send_reset_mac()`, and `rsi_eeprom_read()`.
- Firmware command APIs used by mac80211 include `rsi_set_vap_capabilities()`, `rsi_hal_send_sta_notify_frame()`, `rsi_send_aggregation_params_frame()`, `rsi_hal_load_key()`, `rsi_inform_bss_status()`, `rsi_set_channel()`, `rsi_send_radio_params_update()`, `rsi_send_vap_dynamic_update()`, `rsi_send_block_unblock_frame()`, `rsi_send_rx_filter_frame()`, `rsi_set_antenna()`, `rsi_send_bgscan_params()`, `rsi_send_bgscan_probe_req()`, and `rsi_send_wowlan_request()`.
- Receive-side entry points are `rsi_handle_ta_confirm_type()`, `rsi_handle_card_ready()`, and `rsi_mgmt_pkt_recv()`.
- The common frame-building helper `rsi_send_internal_mgmt_frame()` allocates or receives an SKB, marks it as internal management, queues it on `MGMT_SOFT_Q`, and wakes the common TX scheduler.

## Control flow
During firmware startup, management receive handles card-ready and TA confirmation frames. `rsi_handle_card_ready()` advances the common FSM: from card-not-ready to common-device-params-sent by sending common parameters, then to boot-params-sent by loading boot parameters. TA confirmations drive the next initialization request based on subtype: boot params, EEPROM reads, reset MAC, radio capabilities, BB/RF programming, scan confirmations, power-save confirmations, and background scan probe confirmations. Once MAC init completes, version info is printed, mac80211 can attach, and deferred Bluetooth attachment can happen through common code.

Most transmit-side management commands follow the same pattern: allocate an SKB of the exact command structure size, zero it, cast `skb->data` to the firmware structure, fill the descriptor `len_qno` and frame type, populate firmware-specific fields in little-endian form, `skb_put()` the frame length, and call `rsi_send_internal_mgmt_frame()`. This routes the command through the normal TX scheduler instead of directly touching the bus.

Association and AP control flow is split across VAP and peer frames. `rsi_set_vap_capabilities()` declares or updates a virtual interface, default rates, beacon interval, operating mode, and VAP ID. `rsi_hal_send_sta_notify_frame()` adds or deletes peers and can trigger contention/radio capability updates after AP peer changes. `rsi_inform_bss_status()` coordinates these pieces for STA association/disassociation and AP station add/remove.

Channel and radio paths compute firmware rate/radio fields from the current band, channel width, configured bitrate masks, and hardware model. Scan support sends background scan parameter frames and a firmware probe-request template generated with `ieee80211_probereq_get()`. RX management frames from firmware are copied into SKBs with metadata such as RSSI and channel, then indicated upward through `rsi_indicate_pkt_to_os()`.

The top-level `rsi_mgmt_pkt_recv()` demultiplexes firmware message type. TA confirmations are routed to the init/command confirmation handler. Card-ready indications advance startup. TX status indications update probe request and EAPOL confirmation state. Beacon events send current beacons. WoWLAN wake reasons are decoded for logging. RX 802.11 management packets are forwarded to mac80211.

## Dependencies
- RSI local protocol structures and constants from `rsi_mgmt.h`, `rsi_main.h`, `rsi_ps.h`, `rsi_hal.h`, and `rsi_boot_params.h`.
- Common queueing and thread signaling from `rsi_common.h`.
- mac80211 helpers for probe request generation and RX indication.
- Firmware/HAL lifecycle via `rsi_hal_device_init()` and host-interface send paths outside this file.

## Integration points
- Called by common RX dispatch for `RSI_WIFI_MGMT_Q` and Wi-Fi-alone `RSI_COEX_Q` packets.
- Called by mac80211 callbacks for interface creation, BSS changes, key install, aggregation, channel/power changes, scan, antenna, RX filters, and WoWLAN.
- Feeds internal management SKBs into the common TX scheduler, which then uses the active SDIO or USB host interface.
- Shares FSM state and firmware version/MAC/eeprom data with `struct rsi_common`.

## Risks
- Firmware command structures are packed wire contracts; field size, endian, descriptor length, and queue-number mistakes can silently break firmware behavior.
- Startup is state-machine driven; unexpected confirmations or missing confirmations can stall initialization.
- Many functions allocate SKBs and return errors, but callers do not always unwind higher-level state after a failed firmware command.
- Background scan probe construction combines a firmware header with a mac80211-generated probe request; length fields must stay within firmware limits.
- Key loading handles WEP as a special case and stores AP group key state in `common->key`, making station-add ordering important.
- EEPROM/MAC/radio capability reads are hardware-model dependent and can misconfigure 9113 vs 9116 if `adapter->device_model` is wrong.

## Test/build signals
- Build signals include successful compilation of all firmware frame structures and constants against `rsi_mgmt.h` and `rsi_boot_params.h`.
- Startup success signals: card-ready received, common params sent, boot params loaded, EEPROM MAC/RF reads complete, reset MAC confirmed, radio caps sent, BB/RF programming confirmed, FSM reaches `FSM_MAC_INIT_DONE`.
- Runtime success signals: VAP add/delete, STA connect/disconnect, key install, channel change, RX filter changes, background scan start/stop, WoWLAN request, and antenna selection all produce accepted firmware confirmations.
- Failure signals: TA confirmation subtype logged as unknown, management SKB allocation failures, scan confirmation without matching scan state, WoWLAN wake reason mismatch, or MAC init never completing.
