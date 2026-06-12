# Research: sources/linux/drivers/gpu/drm/amd/display/modules/hdcp/hdcp1_transition.c

## Purpose
This file implements the HDCP 1.x authentication transition logic for HDMI/DVI-style links and DisplayPort links. It does not perform DDC or PSP work directly; instead it consumes `struct mod_hdcp_transition_input_hdcp1` PASS/FAIL fields and produces `struct mod_hdcp_output` timer/state/auth-complete requests.

## Important APIs/Data Structures
- `mod_hdcp_hdcp1_transition()` handles non-DP HDCP 1.x states: active receiver wait, KSV exchange, receiver validation, repeater ready polling, KSV list read, and authenticated maintenance.
- `mod_hdcp_hdcp1_dp_transition()` handles the DisplayPort HDCP 1.x state graph, including DP capability checks, R0' availability, DP repeater ready handling, and MST stream encryption.
- Key inputs are `struct mod_hdcp`, `struct mod_hdcp_event_context`, `struct mod_hdcp_transition_input_hdcp1`, and `struct mod_hdcp_output`.
- Link workarounds are carried through `hdcp->connection.link.adjust.hdcp1`, including `disable`, `postpone_encryption`, and `min_auth_retries_wa`.

## Control Flow
Both exported functions switch on `current_state(hdcp)`. Success paths call `callback_in_ms()`, `set_watchdog_in_ms()`, `set_state_id()`, and eventually `set_auth_complete()`. Failure paths generally call `fail_and_restart_in_ms()`, sometimes with a delay for slow receivers or dongles. Non-DP authenticates directly after R0' validation for non-repeaters, or waits for repeater ready and reads KSV/V'. DP has an additional R0' availability wait and optional MST stream encryption before entering `D1_A4_AUTHENTICATED`.

## Dependencies
The file includes `hdcp.h` for state IDs, PASS/FAIL values, helpers, and `struct mod_hdcp` internals. It depends on execution code elsewhere to populate input fields from DDC and PSP operations before the transition function runs.

## Integration Points
The transition functions are invoked by the HDCP event-processing layer after HDCP 1.x execution. They integrate with callback timers, watchdog timers, retry accounting, authentication-complete signaling, and link/display state through shared `mod_hdcp` fields.

## Risks
Timeout and retry constants are protocol-sensitive and hardware-sensitive: 100 ms, 300 ms, 500 ms, 1000 ms, and 5000 ms values affect interoperability. The DP retry logic around revoked KSVs, slow receivers, and `min_auth_retries_wa` can change user-visible black-screen behavior. Repeater paths rely on correct `conn->is_repeater` and device-count inputs.

## Test/Build Signals
Build coverage should compile this file with the rest of the AMD display HDCP module. Useful runtime signals include state transitions to `H1_A45_AUTHENTICATED` or `D1_A4_AUTHENTICATED`, watchdog timeout handling in repeater waits, retry counters, and DDC/PSP input PASS/FAIL traces.
