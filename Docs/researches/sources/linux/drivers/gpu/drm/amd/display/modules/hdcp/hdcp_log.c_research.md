# Research: sources/linux/drivers/gpu/drm/amd/display/modules/hdcp/hdcp_log.c

## Purpose
This file implements HDCP diagnostic formatting: binary message dumps, DDC trace emission, and conversion of status/state IDs to strings.

## Important APIs/Data Structures
- `mod_hdcp_dump_binary_message()` formats bytes as uppercase hex into a caller-provided buffer.
- `mod_hdcp_log_ddc_trace()` emits the current HDCP 1.x or 2.x message buffers through trace macros.
- `mod_hdcp_status_to_str()` converts `enum mod_hdcp_status` values using `MOD_HDCP_STATUS_LIST`.
- `mod_hdcp_state_id_to_str()` converts HDCP state IDs into readable state names.

## Control Flow
The binary dump function computes required buffer size and only writes if the destination is large enough. DDC tracing branches on `is_hdcp1(hdcp)` or `is_hdcp2(hdcp)` and logs the relevant message buffers. State/status conversion uses switch statements with a fallback string for unknown values.

## Dependencies
The file includes `hdcp.h`, which brings in logging macros, state IDs, `MOD_HDCP_STATUS_LIST`, and message structures. It uses `sprintf()` for formatting and DRM/pr_debug logging through macros defined in `hdcp_log.h`.

## Integration Points
`HDCP_AUTH_COMPLETE_TRACE()` calls `mod_hdcp_log_ddc_trace()` on successful authentication. Error and state-transition traces use `mod_hdcp_status_to_str()` and `mod_hdcp_state_id_to_str()`.

## Risks
State string coverage must stay synchronized with the state enum; missing states degrade logs but do not change auth behavior. `mod_hdcp_dump_binary_message()` silently emits nothing when the buffer is too small, so trace absence can be mistaken for missing DDC traffic.

## Test/Build Signals
Build should catch missing state constants or status macro changes. Runtime signals are readable HDCP state/status names in debug logs and DDC traces containing expected HDCP 1.x/2.x message names after auth completion.
