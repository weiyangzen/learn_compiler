# Research: sources/linux/drivers/gpu/drm/amd/display/modules/hdcp/hdcp_log.h

## Purpose
This header centralizes HDCP logging macros for errors, state-machine events, top-level operations, DDC message dumps, and authentication completion traces.

## Important APIs/Data Structures
- Base macros: `HDCP_LOG_ERR`, `HDCP_LOG_VER`, `HDCP_LOG_FSM`, `HDCP_LOG_TOP`, `HDCP_LOG_DDC`, and `HDCP_LOG_TRA`.
- Trace macros include `HDCP_ERROR_TRACE`, HDCP enable/disable traces, display add/remove traces, input PASS/FAIL traces, `HDCP_NEXT_STATE_TRACE`, timeout/CPIRQ event traces, DDC read/write traces, and `HDCP_AUTH_COMPLETE_TRACE`.
- Macros expect a `struct mod_hdcp *hdcp` with `config.index`, `state`, `auth.msg`, and scratch `buf` fields.

## Control Flow
The macros expand inline at call sites. DDC trace macros call `mod_hdcp_dump_binary_message()` before logging. `HDCP_EVENT_TRACE()` chooses timeout or CPIRQ logging based on event ID, and `HDCP_NEXT_STATE_TRACE()` includes watchdog delay information when present in output.

## Dependencies
This header depends on DRM debug/pr_debug logging APIs, `mod_hdcp_dump_binary_message()`, `mod_hdcp_status_to_str()`, and `mod_hdcp_state_id_to_str()`. It is intended to be included indirectly through HDCP implementation headers.

## Integration Points
The transition, PSP, DDC, and top-level HDCP code use these macros for trace consistency. `HDCP_AUTH_COMPLETE_TRACE()` ties successful authentication to DDC message dump logging.

## Risks
Macros evaluate structure fields directly and assume valid `hdcp` and `output` pointers. DDC read/write tracing formats binary data even when logging may be disabled, as noted by the TODO, which can add overhead on hot paths.

## Test/Build Signals
Build should validate all referenced helpers and fields. Runtime signals include `[HDCP_TOP]` and `[HDCP_DDC]` debug lines, PASS/FAIL input traces, and watchdog-aware next-state logs.
