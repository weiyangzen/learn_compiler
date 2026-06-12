# Research: sources/linux/drivers/gpu/drm/amd/display/modules/hdcp/hdcp2_transition.c

## Purpose
This file implements HDCP 2.x transition decisions for HDMI/DVI-style links and DisplayPort links. It converts execution PASS/FAIL inputs and event context into next states, retry delays, watchdog timers, and authentication-complete output.

## Important APIs/Data Structures
- `mod_hdcp_hdcp2_transition()` handles HDMI/DVI-style HDCP 2.x states from capability probing through AKE, locality check, SKE, repeater authentication, stream management, and encryption.
- `mod_hdcp_hdcp2_dp_transition()` handles the analogous DP state graph with DP-specific content stream type, link integrity, and MST stream encryption behavior.
- Important state inputs are `struct mod_hdcp_transition_input_hdcp2`, `struct mod_hdcp_event_context`, `struct mod_hdcp_connection`, and `struct mod_hdcp_link_adjustment_hdcp2`.

## Control Flow
Each function switches on `current_state(hdcp)`. Capability failures disable HDCP 2.x and return to `HDCP_INITIALIZED`. AKE init starts watchdogs; certificate/H'/pairing phases poll until ready or timeout. Stored-Km paths fall back to no-stored-Km on H' validation failure. Locality check can use firmware combo read or software fallback. Repeater flows wait for receiver ID lists, send ACK, run stream management, then enable encryption.

## Dependencies
The file includes `hdcp.h` for state IDs, helper macros, output manipulation, and structure definitions. It depends on `hdcp2_execution.c` to populate input flags and on PSP/DDC code indirectly through those inputs.

## Integration Points
The transition layer integrates with the HDCP top-level event loop through `mod_hdcp_output`: callback scheduling, watchdog setup, watchdog-stop behavior via state changes, and `set_auth_complete()`. It also mutates link adjustment flags such as `force_no_stored_km`, `force_type`, and `use_fw_locality_check`.

## Risks
Protocol timing constants and retry limits are central risk: AKE, H', pairing, receiver ID list, and stream-ready waits use fixed delays. Repeater reauth can interrupt encryption or stream management at several states. DP link integrity failure can force HDCP 2.x content type 0 after retry, which affects policy behavior.

## Test/Build Signals
Build should catch state ID mismatches against `hdcp_log.c` and `hdcp.h`. Runtime tests should exercise non-repeater auth, repeater auth, CPIRQ-triggered reauth, stored-Km fallback, locality firmware fallback, DP MST stream encryption, and stream-management retry exhaustion.
