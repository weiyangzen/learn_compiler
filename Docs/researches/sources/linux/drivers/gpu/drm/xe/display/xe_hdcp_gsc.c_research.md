# Research: sources/linux/drivers/gpu/drm/xe/display/xe_hdcp_gsc.c

## Purpose
This file implements HDCP 2.x GSC message transport for Xe display by allocating a command buffer, checking GSC readiness, submitting HECI messages through GSC, and exposing the Intel HDCP GSC interface.

## Important APIs/data structures
- `struct intel_hdcp_gsc_context` stores the Xe device, command BO, and GGTT input/output command addresses.
- `intel_hdcp_gsc_check_status()` verifies media GT and GSC firmware/proxy readiness.
- `intel_hdcp_gsc_initialize_message()`, `intel_hdcp_gsc_context_alloc()`, and `intel_hdcp_gsc_context_free()` manage the two-page command BO.
- `xe_gsc_send_sync()` submits a packet and checks pending/output headers.
- `intel_hdcp_gsc_msg_send()` emits the GSC header, copies input payload, retries pending responses, and copies output payload.
- `xe_display_hdcp_interface` publishes the callbacks.

## Control flow
Status checking finds the root tile media GT, verifies GSC firmware availability, takes runtime PM and forcewake, then checks proxy initialization. Context allocation creates a two-page GGTT BO, using the first page for input and the second for output. Sending validates message sizes against one page minus header, emits a HECI header for HDCP address 18, submits synchronously, retries pending responses up to 20 times with 50 ms sleeps, and copies the response payload after the GSC header.

## Dependencies
The file depends on Linux delay helpers, DRM logging, Intel HDCP interface definitions, GSC command header ABI, Xe BO/mapping helpers, Xe forcewake, GSC proxy/submit helpers, PM guards, and GuC firmware availability helpers.

## Integration points
`xe_display.c` registers `xe_display_hdcp_interface` with shared display. HDCP authentication code calls these callbacks to communicate with firmware through the media GT's GSC engine.

## Risks
HDCP GSC requires media GT and initialized GSC firmware; absent media GT disables the path. Message size is limited to one page minus the GSC header. Pending responses rely on bounded retry timing. Forcewake acquisition failure prevents status validation.

## Test/build signals
Build signals are successful linkage with GSC and HDCP interfaces. Runtime signals include GSC readiness logs, successful HDCP command submission, no `-ENOSPC` for valid messages, bounded pending retries, and successful HDCP 2.x authentication.
