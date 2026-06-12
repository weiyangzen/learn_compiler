# Research: sources/linux/drivers/net/wireless/ath/ath9k/wmi.c

## Purpose
`wmi.c` implements the ath9k_htc WMI control channel. It allocates WMI state, connects to the HTC control service, sends serialized firmware commands, matches command responses by sequence number, queues asynchronous events, and dispatches those events from a tasklet.

## Important APIs/Data Structures
- `ath9k_init_wmi(struct ath9k_htc_priv *priv)` allocates `struct wmi` and initializes queues, locks, completions, mutexes, pending lists, and the event tasklet.
- `ath9k_wmi_connect(struct htc_target *htc, struct wmi *wmi, enum htc_endpoint_id *wmi_ctrl_epid)` connects callbacks to `WMI_CONTROL_SVC`.
- `ath9k_wmi_cmd(...)` builds an skb, serializes through `op_mutex`, issues a command, waits for completion, and handles timeouts.
- `ath9k_wmi_event_tasklet(struct tasklet_struct *t)` dispatches queued WMI events such as SWBA, fatal, and TX status.
- `ath9k_wmi_ctrl_rx` separates asynchronous events from command responses and validates response sequence numbers.
- `ath9k_stop_wmi`, `ath9k_destroy_wmi`, and `ath9k_wmi_event_drain` stop command intake, free state, and purge pending events.
- `wmi_cmd_to_name` maps command IDs to debug names.

## Control Flow
Command flow allocates an skb with HTC/WMI headroom, copies the payload, locks `op_mutex`, writes a WMI header with incremented sequence number, records the response buffer under `wmi_lock`, sends via HTC, and waits on `cmd_wait`. RX flow drops packets when stopped or malformed, queues event IDs with bit `0x1000`, or completes the matching command response. The event tasklet ignores events before probe initialization completes and dispatches known event IDs.

## Dependencies
- Includes `htc.h`, which brings in WMI types, HTC endpoint APIs, ath9k_htc private state, and mac80211 helpers.
- Depends on skb queues, tasklets, spinlocks, completions, mutexes, and workqueue APIs.
- Calls `htc_connect_service`, `htc_send_epid`, `ath9k_htc_swba`, `ath9k_htc_txstatus`, and `ath9k_htc_reset`.

## Integration Points
- WMI is the firmware command transport for ath9k_htc devices.
- SWBA events feed beacon generation, fatal events schedule reset work, and TX status events feed USB transmit completion.
- The command API is used by higher-level HTC driver code and macros in `wmi.h`.

## Risks
- Only one command can be outstanding because response state is stored in `struct wmi`; callers must respect `op_mutex`.
- Timeouts clear `last_seq_id`, so a late response is intentionally discarded.
- `ath9k_wmi_rsp_callback` copies `cmd_rsp_len` bytes without deriving the available response length here, so callers must request correct response sizes for the command.
- Event handling drops TX status while TX drain is active, which is intentional but sensitive to locking.

## Test/Build Signals
- Build coverage needs ath9k_htc with HTC/WMI support.
- Runtime signals include successful WMI service connection, command completion before timeout, correct firmware version or register command responses, SWBA handling, TX status processing, and reset scheduling after fatal events.
- Stress tests should exercise command timeout, stop/drain, and device unplug paths.
