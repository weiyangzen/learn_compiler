# Research: sources/linux/drivers/gpu/drm/amd/display/modules/hdcp/hdcp1_execution.c

## Purpose
Implements the execution side of the HDCP 1.x authentication state machine for HDMI/DVI and DisplayPort links. It performs DDC/AUX reads/writes, PSP session operations, validation checks, repeater handling, and authenticated-state maintenance.

## Important APIs/data structures
Public functions are `mod_hdcp_execute_and_set`, `mod_hdcp_hdcp1_execution`, and `mod_hdcp_hdcp1_dp_execution`. Internal checks validate BKSV bit count, KSV readiness, DP HDCP capability, DP R0 prime readiness, DP link integrity, reauth requests, max cascade/device limits, and downstream device count. Execution state handlers include active RX wait, KSV exchange, RX validation/repeater test, authenticated maintenance, ready wait, KSV-list read, DP capability check, DP R0 wait, and DP authenticated checks.

## Control flow
Each state handler first validates the expected event type, then calls protocol actions through `mod_hdcp_execute_and_set`, which updates transition-input flags to PASS or FAIL and records traces. HDMI/DVI flows use BKSV/BCAPS/R0/BSTATUS/KSV FIFO reads. DP flows add capability detection, CPIRQ/watchdog waiting for R0 prime, BINFO reads, link-integrity checks, and MST stream encryption.

## Dependencies
Includes `hdcp.h` and uses DRM HDCP/DP helper macros such as BKSV/device-count/cascade checks and DP BSTATUS/BCAPS bits. It depends on DDC and PSP functions declared in `hdcp.h`.

## Integration points
Dispatched by `hdcp.c` for HDCP1 state ranges. Transition files consume the PASS/FAIL flags set here to choose next states and timers.

## Risks
BKSV validation casts copied bytes into a 64-bit value and assumes expected byte handling. Repeater device-count logic allows MST internal-panel quirks but still rejects zero devices. Unexpected events mark the event context instead of performing actions.

## Test/build signals
Build requires DDC/PSP helper symbols and DRM HDCP macros. Runtime validation should cover valid/invalid BKSVs, HDMI and DP receiver readiness, R0/Ri validation, repeater KSV FIFO reads, max cascade/device failures, DP CPIRQ link failure, reauth request handling, and MST stream encryption enablement.
