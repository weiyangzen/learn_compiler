# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_gsc_uc_heci_cmd_submit.c

## Purpose
This file emits GPU commands that submit HECI packets to the GSC engine, supporting both privileged firmware/internal flows and non-privileged client packet submission.

## Important APIs/Data Structures
`struct gsc_heci_pkt` models the packet consumed by `GSC_HECI_CMD_PKT`. Public APIs are `intel_gsc_uc_heci_cmd_submit_packet()`, `intel_gsc_uc_heci_cmd_emit_mtl_header()`, and `intel_gsc_uc_heci_cmd_submit_nonpriv()`. The non-privileged path uses `struct intel_gsc_heci_non_priv_pkt`.

## Control Flow
The privileged submit path creates a request on the GSC context, emits the packet command, optionally emits an init breadcrumb and flush, submits the request, waits up to `GSC_HECI_REPLY_LATENCY_MS`, then checks request errors. Header emission fills validity marker, HECI addresses, message size, host session, and flags. The non-privileged path emits a compact packet into an existing request ring.

## Dependencies
It depends on `intel_ring_begin/advance`, i915 request lifetime/wait APIs, engine flush/breadcrumb hooks, GSC command definitions, and the GSC UC context.

## Integration Points
GSC firmware compatibility queries and proxy message exchange use this file to send HECI packets through the GSC engine. External clients can use the non-privileged packet form through higher-level call paths.

## Risks
Incorrect addresses or sizes can make GSC read/write the wrong GGTT memory. Request timeout or engine errors propagate as command failure. Header fields must match MTL GSC protocol expectations.

## Test/Build Signals
Build signal is successful linkage with GSC firmware/proxy code. Runtime signals include completed requests without timeout and valid HECI replies with expected markers/sizes.
