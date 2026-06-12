# Research: sources/linux/drivers/gpu/drm/i915/i915_hdcp_gsc.c

## Purpose
This file implements the i915 display-parent HDCP-over-GSC interface. It allocates a GGTT-pinned command buffer, formats HECI/GSC headers, submits synchronous HDCP messages through the media GT's GSC uC, validates replies, and exposes callbacks for display HDCP code.

## Important APIs/Data Structures
- Local `struct intel_hdcp_gsc_context` stores `i915`, pinned VMA, input command page, and output command page.
- `intel_hdcp_gsc_check_status()` verifies that a media GT GSC firmware exists and is running.
- `intel_hdcp_gsc_context_alloc()` and `intel_hdcp_gsc_context_free()` allocate/free HDCP message context.
- `intel_hdcp_gsc_initialize_message()` creates a two-page shmem GEM object, maps it, obtains a GGTT VMA, and pins it globally/high.
- `intel_hdcp_gsc_msg_send()` formats and submits one HDCP message and copies the reply.
- `i915_display_hdcp_interface` exports the callbacks.

## Control Flow
Status checks require `i915->media_gt`, a GSC uC object, and running firmware. Context allocation zero-allocates the wrapper, creates a two-page shmem object, maps it with a coherent map type, uses the first page for input and the second for output, pins a GGTT VMA, zeros the object, and stores the pointers.

Message send first verifies that the GT uses GSC uC and that input/output payloads fit within a page minus the GSC header. It clears the input/output regions, generates a host session ID, emits an MTL HECI header for the HDCP address, copies the caller payload after the header, and submits with `intel_gsc_uc_heci_cmd_submit_packet()`. If the output header reports message pending, it resubmits up to 20 times with 50 ms sleeps. It validates the output marker/status, bounds the reply size for diagnostics, and copies the output payload to the caller buffer.

## Dependencies
The file depends on GEM shmem object creation, object pin mapping, VMA instance/pin/release, media GT access, GSC uC HECI command submission/header helpers, random bytes, sleeps, DRM logging, and display HDCP interface types.

## Integration Points
`i915_driver.c` installs `i915_display_hdcp_interface` in the display parent interface. Display HDCP 2.2 code uses these callbacks to check GSC readiness, allocate a context under its component mutex, send messages, and free resources.

## Risks
The code assumes a media GT for GSC; platforms without one return not ready or `-ENODEV`. Message sizes are page-limited. Pending replies are retried a fixed number of times, so slow firmware can fail. The final `memcpy()` copies `msg_out_len` even if `reply_size` is smaller, relying on zeroed output and caller expectations. VMA pin/map lifetime must be paired through context free.

## Test/Build Signals
Build coverage requires HDCP display interface and GSC uC headers. Runtime validation includes HDCP status checks on GSC-capable platforms, successful HDCP message exchange, retry behavior for pending messages, and clean context teardown.
