# Research: sources/linux/drivers/gpu/drm/amd/display/modules/hdcp/hdcp2_execution.c

## Purpose
This file performs HDCP 2.x per-state execution. It reads receiver status and messages through DDC helpers, invokes PSP cryptographic preparation/validation helpers, and fills `struct mod_hdcp_transition_input_hdcp2` for the transition layer.

## Important APIs/Data Structures
- `mod_hdcp_hdcp2_execution()` dispatches HDMI/DVI-style HDCP 2.x state execution.
- `mod_hdcp_hdcp2_dp_execution()` dispatches DP HDCP 2.x state execution.
- Helper checks include `check_hdcp2_capable()`, `check_ake_cert_available()`, `check_h_prime_available()`, `check_pairing_info_available()`, `poll_l_prime_available()`, `check_stream_ready_available()`, `check_device_count()`, and `process_rxstatus()`.
- The file reads and writes fields in `hdcp->auth.msg.hdcp2`, `hdcp->connection.trace`, and `event_ctx->rx_id_list_ready`.

## Control Flow
The dispatchers switch on `current_state(hdcp)` and call a matching static executor. Each executor first filters expected events (`CALLBACK`, `CPIRQ`, or `WATCHDOG_TIMEOUT`) and marks `event_ctx->unexpected_event` for invalid events. Most work is sequenced through `mod_hdcp_execute_and_set()`, which maps a concrete helper result into a transition input PASS/FAIL slot. CPIRQ paths primarily call `process_rxstatus()` to detect reauth, DP link integrity failure, or ready receiver ID lists.

## Dependencies
The file includes `linux/delay.h` for `msleep()` and `hdcp.h` for all HDCP helpers, protocol macros, state IDs, and structures. It depends on `hdcp_ddc.c` APIs for message transport and `hdcp_psp.c` APIs for cryptographic message preparation/validation.

## Integration Points
This is the execution half paired with `hdcp2_transition.c`. It also integrates with DDC for RXSTATUS and HDCP 2.x message reads/writes, PSP for AKE/LC/SKE/repeater validation, and event scheduling through the event context.

## Risks
Polling behavior differs between DP and HDMI; HDMI message availability is derived from RXSTATUS message size while DP uses status bits. `check_device_count()` intentionally accepts some MST internal-panel behavior by allowing tracked displays to exceed device count by one; changing that can regress MST repeaters. Locality check fallback and sleeps are timing-sensitive.

## Test/Build Signals
Compile-time signals include references to all DDC/PSP helpers and HDCP 2.2 protocol macros. Runtime validation should cover successful HDMI and DP auth, CPIRQ reauth, repeater receiver ID list readiness, stream-management retry behavior, and invalid-event handling.
