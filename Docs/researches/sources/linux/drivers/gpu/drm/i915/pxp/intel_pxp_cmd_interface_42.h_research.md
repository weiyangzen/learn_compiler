# Research: sources/linux/drivers/gpu/drm/i915/pxp/intel_pxp_cmd_interface_42.h

## Purpose
Defines PXP firmware command packet formats for API 4.2, used mainly by the legacy MEI/TEE transport and stream-key invalidation format.

## Important APIs/data structures
Defines `PXP42_CMDID_INIT_SESSION`, `PXP42_CMDID_INVALIDATE_STREAM_KEY`, `struct pxp42_create_arb_in/out`, and `struct pxp42_inv_stream_key_in/out`. `PXP42_ARB_SESSION_MODE_HEAVY` selects arb-session protection mode.

## Control flow
No code executes here; structures are packed command payload contracts populated by TEE and GSC-CS backend code.

## Dependencies
Includes Linux types and common PXP command header definitions from `intel_pxp_cmd_interface_cmn.h`.

## Integration points
Used by `intel_pxp_tee.c` for API 4.2 session create/invalidate and by `intel_pxp_gsccs.c` for invalidation payloads with API 4.3 headers.

## Risks
Packed layout must match firmware ABI exactly. Reusing invalidation structs across API versions requires carefully setting `api_version` and header stream fields.

## Test/build signals
Build validates struct availability. Runtime firmware status in backend responses is the main signal for ABI mismatch or platform configuration problems.
