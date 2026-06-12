# Research: sources/linux/drivers/gpu/drm/amd/display/modules/hdcp/hdcp.c

## Purpose
Implements the top-level HDCP module interface and dispatcher for AMD display HDCP authentication. It manages connection/display lifecycle, authentication reset, event processing, error tracing, and signal-to-operation-mode mapping.

## Important APIs/data structures
Public APIs include `mod_hdcp_get_memory_size`, `mod_hdcp_setup`, `mod_hdcp_teardown`, `mod_hdcp_add_display`, `mod_hdcp_remove_display`, `mod_hdcp_update_display`, `mod_hdcp_query_display`, `mod_hdcp_reset_connection`, `mod_hdcp_process_event`, and `mod_hdcp_signal_type_to_operation_mode`. Internal helpers include `push_error_status`, `is_cp_desired_hdcp1/2`, `execution`, `transition`, `reset_authentication`, `reset_connection`, and `update_display_adjustments`.

## Control flow
Events pass through `execution()` for current-state work and `transition()` for next-state selection. Initial state chooses HDCP2, HDCP1, or CP-not-desired based on link mode, display adjustments, revoke flags, and retry disable flags. Display add/remove/update resets authentication, updates topology, clears retries/traces, and schedules callbacks. Processed CPIRQ events also clear CP IRQ status.

## Dependencies
Includes `hdcp.h`, which brings in state IDs, transition inputs, helper predicates, DDC/PSP prototypes, and logging macros.

## Integration points
Called by DM/DC HDCP policy code when links/displays change or timers/IRQs fire. Delegates protocol-specific behavior to HDCP1/HDCP2 execution and transition files plus PSP and DDC helpers.

## Risks
Incorrect reset sequencing can leave sessions or timers alive. Retry limits can disable HDCP1/HDCP2 after repeated failures. `update_display_adjustments` only handles a narrow MST stream-encryption re-enable case and otherwise reports not implemented.

## Test/build signals
Build signals depend on all HDCP object files linking. Runtime validation should cover setup/teardown, add/remove/update idempotency, query encryption status, callback/watchdog outputs, CPIRQ clearing, retry disable behavior, and mode mapping for HDMI/DVI/DP/eDP/MST.
