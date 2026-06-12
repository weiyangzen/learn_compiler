# Research: sources/linux/drivers/net/wireless/rsi/rsi_main.h

## Purpose
`rsi_main.h` is the central private state header for the RSI 91x WLAN driver. It defines debug zones, driver FSM states, queue and frame constants, station/VIF/common/adapter structures, scan and WoWLAN state, rate configuration, and the host-interface operations table used to abstract SDIO and USB transports.

## Important APIs/data structures
- Debug zones `ERR_ZONE`, `INFO_ZONE`, `INIT_ZONE`, `MGMT_TX_ZONE`, `MGMT_RX_ZONE`, `DATA_TX_ZONE`, `DATA_RX_ZONE`, `FSM_ZONE`, and `ISR_ZONE` drive `rsi_dbg()`.
- `enum RSI_FSM_STATES` models firmware initialization from `FSM_FW_NOT_LOADED` through `FSM_MAC_INIT_DONE`.
- Queue constants define software queues, hardware queues, WME mappings, watermarks, descriptor size, and max VIF/station counts.
- `struct rsi_sta` stores per-station mac80211 pointer, firmware station ID, BA sequence starts, and aggregation flags.
- `struct skb_info` overlays `IEEE80211_TX_INFO.driver_data` for RSI-specific TX/RX metadata including RSSI, channel, TID, station ID, VIF, and key state.
- `struct rsi_bgscan_params`, `struct cqm_info`, `struct rsi_9116_features`, and `struct rsi_rate_config` hold background scan, RSSI threshold, 9116 feature, and fixed-rate state.
- `struct rsi_common` is the shared driver control block containing TX queues/thread, locks, band/channel/rate/security state, FSM, WMM, coex, power/WoWLAN, AP station table, P2P/ROC, scan, and feature state.
- `struct rsi_hw` is the adapter-level object containing `struct rsi_common`, mac80211 HW/VIF pointers, device model, transport identity, block size, PS state, firmware/debugfs/eeprom/interrupt fields, transport-private pointer, host ops, and queue/timeout callbacks.
- `struct rsi_host_intf_ops` abstracts transport functions for packet IO, register IO, firmware block writes, reinit, and TA reset.

## Control flow
This header does not run code, but its structures define the control flow for the whole driver. Common init allocates `struct rsi_hw` and `struct rsi_common`, then transport probe fills transport fields and host ops. Management startup advances `common->fsm_state` through the enum. mac80211 callbacks mutate VIF, station, rate, security, power-save, scan, and WoWLAN fields. TX scheduling uses the queue arrays, WMM state, and transport queue callbacks. RX uses `skb_info` to carry firmware metadata into mac80211 status. Suspend/resume and remain-on-channel use the WoWLAN and ROC members.

## Dependencies
- Linux SKB and mac80211 headers.
- Public RSI net header `<net/rsi_91x.h>` for queue/protocol constants.
- `rsi_ps.h` for power-save state and parameter structures.
- Many declarations are consumed by all listed C files and several unlisted RSI implementation files.

## Integration points
- Primary shared header across common, mac80211, management, power-save, HAL, SDIO, USB, debugfs, and coexistence code.
- Host-interface ops are installed by `rsi_91x_sdio.c` or `rsi_91x_usb.c` and consumed by HAL/TX paths.
- `struct rsi_common` is the rendezvous point for firmware management state, mac80211 state, transport state, and optional BT coexistence.
- `struct rsi_hw` ties kernel device/mac80211 state to transport-private data and firmware/HAL controls.

## Risks
- Shared mutable fields have different locking expectations; misuse can create races between mac80211 callbacks, RX threads, TX thread, and PM paths.
- Structure fields are used by conditional debugfs/coex/PM code; additions must preserve initialization and teardown paths.
- Queue and station/VIF limits are hard-coded and must match firmware capabilities advertised in management frames.
- `skb_info` is stored in mac80211 control buffer space; size changes must remain within available driver data.
- Host-interface operation pointers must be fully initialized before HAL or TX paths run.

## Test/build signals
- Build signals: all RSI modules compile with consistent structure layout and callback prototypes, with and without optional debugfs/coex/PM.
- Runtime success signals: FSM reaches MAC init, TX/RX queues function, VIF/station IDs stay bounded, scan/WoWLAN/ROC state is coherent, and host ops point to the active transport.
- Failure signals: NULL host op calls, invalid VAP/station indexes, queue watermark stalls, stale WoWLAN flags after resume, or lockdep reports involving shared common fields.
