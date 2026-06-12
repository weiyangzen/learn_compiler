# Research: sources/linux/drivers/net/wireless/ath/ath9k/wmi.h

## Purpose
`wmi.h` defines the ath9k_htc WMI protocol ABI and driver-side WMI state. It describes command/event IDs, packed firmware message payloads, TX status encoding, register write/RMW payloads, and helper macros for issuing common WMI commands.

## Important APIs/Data Structures
- `struct wmi_cmd_hdr` is the packed command/event header with big-endian command ID and sequence number.
- Event payloads include `struct wmi_event_txrate`, `struct wmi_fw_version`, `struct wmi_event_swba`, and `struct wmi_event_txstatus`.
- TX status uses `HTC_MAX_TX_STATUS`, `ATH9K_HTC_TXSTAT_*` flag/mask constants, `struct __wmi_event_txstatus`, and `struct ath9k_htc_tx_event`.
- `enum wmi_cmd_id` lists target command IDs for firmware version, interrupt control, TX/RX control, node/VAP operations, register access, stats, aggregation, and bitrate masks.
- `enum wmi_event_id` lists asynchronous target events such as target-ready, SWBA, fatal, TX timeout, beacon miss, DELBA, and TX status.
- `struct wmi` stores HTC connection state, command serialization, event queue/tasklet, response buffer state, stopped flag, pending TX events, and batched register write/RMW buffers.
- Prototypes expose WMI lifecycle, connect, command, tasklet, fatal work, drain, stop, and destroy functions.

## Control Flow
The header has no runtime flow, but defines the state used by `wmi.c`: commands are serialized through `op_mutex`, matched by `last_seq_id`, completed through `cmd_wait`, and asynchronous events are queued to `wmi_event_queue` for tasklet dispatch. `WMI_CMD` and `WMI_CMD_BUF` macros wrap `ath9k_wmi_cmd` with a default two-second timeout and local `cmd_rsp` response.

## Dependencies
- Depends on HTC endpoint types, `struct ath9k_htc_priv`, skb queues, tasklets, mutexes, completions, spinlocks, atomics, and list heads from surrounding ath9k_htc includes.
- Uses firmware ABI endianness annotations (`__be16`, `__be32`, `__be64`) and packed structures.

## Integration Points
- Included by HTC driver code that sends firmware commands or handles WMI events.
- The register batching arrays support higher-level register access helpers.
- TX status definitions bridge firmware reports into mac80211 TX completion and rate-control reporting.

## Risks
- This file is a firmware ABI contract; changing enum values or packed layouts would break host/firmware communication.
- `MAX_CMD_NUMBER` and `MAX_RMW_CMD_NUMBER` bound batched register commands; callers must avoid overflow and honor mutexes.
- The helper macros assume variables such as `priv`, `ret`, and `cmd_rsp` are in scope, making them convenient but context-sensitive.

## Test/Build Signals
- Compile checks should include all ath9k_htc command users and WMI event handlers.
- Runtime signals include successful command/response sequence matching, correct decoding of TX status fields, and reliable event dispatch.
- Firmware compatibility is validated by basic command tests such as firmware-version, register read/write, and normal TX status processing.
