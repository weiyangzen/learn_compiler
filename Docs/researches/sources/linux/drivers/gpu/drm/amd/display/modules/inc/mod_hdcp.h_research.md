# Research: sources/linux/drivers/gpu/drm/amd/display/modules/inc/mod_hdcp.h

## Purpose
This header is the public HDCP module API for display manager code. It defines statuses, link/display configuration data, DDC/PSP hooks, output timer requests, tracing summaries, and lifecycle/event functions.

## Important APIs/Data Structures
- `enum mod_hdcp_status` is generated from `MOD_HDCP_STATUS_LIST` and covers generic, HDCP 1.x, DDC, HDCP 2.x, PSP, and locality failures.
- `struct mod_hdcp_ddc` defines transport callback hooks for I2C, DPCD, and atomic write/poll/read operations.
- `struct mod_hdcp_link`, `struct mod_hdcp_display`, `struct mod_hdcp_link_adjustment`, and `struct mod_hdcp_display_adjustment` describe topology and policy adjustments.
- Public APIs include `mod_hdcp_setup()`, `mod_hdcp_teardown()`, display add/remove/update/query, connection reset, event processing, string conversion, and signal-to-mode conversion.

## Control Flow
The header has no implementation flow. The intended lifecycle is allocate via `mod_hdcp_get_memory_size()`, call setup per link, add displays after stream enable, process callback/watchdog/CPIRQ events through `mod_hdcp_process_event()`, update or query state as needed, and tear down on link destruction.

## Dependencies
It includes `os_types.h` and `signal_types.h`, and references display-core concepts indirectly through link/display fields and signal conversion. It exposes opaque `struct mod_hdcp` ownership to the display manager.

## Integration Points
This is the main interface between DC/DM and the HDCP internals. DDC callbacks connect hardware transport, PSP config connects firmware services, and `mod_hdcp_output` connects HDCP state transitions to external timer scheduling.

## Risks
Many fields are compact bitfields; value range and initialization matter. `MAX_NUM_OF_DISPLAYS` is fixed at 6, so MST assumptions depend on that cap. Output timer flags must be consumed correctly by callers or the state machine can stall.

## Test/Build Signals
Build coverage should include all external users of this header. Runtime signals include correct event scheduling from `mod_hdcp_output`, accurate `mod_hdcp_query_display()` encryption status, and stable behavior for add/remove/update/reset flows.
