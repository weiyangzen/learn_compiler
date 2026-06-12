# Research: sources/linux/drivers/net/wireless/marvell/libertas/cmdresp.c

## Purpose
This file handles firmware command responses and asynchronous firmware events for Libertas. It validates responses against the current command, invokes command callbacks, updates power-save state, completes waiters, and translates firmware events into cfg80211/netdev state changes.

## Important APIs/Data Structures
Public APIs are `lbs_mac_event_disconnected()`, `lbs_process_command_response()`, and `lbs_process_event()`. Important state is `priv->cur_cmd`, command sequence numbers, response/result fields in `struct cmd_header`, PS state fields, event codes such as deauth/disassoc/link lost/sleep/awake/MIC errors, and cfg80211 notification helpers from `cfg.h`.

## Control Flow
`lbs_process_command_response()` locks command state, checks that a current command exists, validates sequence and response command ID, handles firmware defer, deletes the command timer, updates PS state for `CMD_802_11_PS_MODE`, handles command errors, invokes the command callback, and completes the command node. `lbs_process_event()` switches on firmware event IDs and calls disconnect, sleep confirmation, wake confirmation, MIC failure, or logging paths.

## Dependencies
It depends on cfg80211 notifications, command helpers from `cmd.h`, sleep/timer primitives, unaligned data support through included kernel headers, and `lbs_private` locking discipline.

## Integration Points
Bus/main interrupt handling passes command response buffers to `lbs_process_command_response()` and event IDs to `lbs_process_event()`. The command engine relies on this file to wake synchronous command waiters. `cfg.c` notification helpers bridge disconnect and MIC errors to cfg80211.

## Risks
Invalid or mismatched firmware responses leave commands incomplete unless timeout handling recovers. Firmware `DEFER` deliberately lets the command time out and be resubmitted. Disconnect handling sleeps for one second to avoid supplicant races, which affects event latency. PS state transitions must coordinate with queued commands and sleep confirmation.

## Test/Build Signals
Signals include valid command responses completing the right command, invalid sequence/command logging without corruption, PS enter/exit responses updating state, deauth/disassoc/link-lost events stopping queues and notifying cfg80211, host/deep sleep awake events waking wait queues, and MIC events reaching cfg80211.
