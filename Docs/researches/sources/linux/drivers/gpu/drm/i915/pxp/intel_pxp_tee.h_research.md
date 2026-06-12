# Research: sources/linux/drivers/gpu/drm/i915/pxp/intel_pxp_tee.h

## Purpose
Declares the PXP TEE backend API for component lifecycle, arb session creation, and stream messaging.

## Important APIs/data structures
Includes `intel_pxp.h` and exposes component init/fini, `intel_pxp_tee_cmd_create_arb_session()`, and `intel_pxp_tee_stream_message()`.

## Control flow
No executable control flow. The implementation handles component binding and messaging.

## Dependencies
Depends on PXP public declarations and standard size/types visible through included headers.

## Integration points
Used by PXP core, session management, and HuC auth code when routing through MEI/TEE transport.

## Risks
Header does not declare `intel_pxp_tee_end_arb_fw_session()` even though other PXP headers expose it; API ownership is split and should be kept consistent.

## Test/build signals
Compile/link checks catch missing TEE backend symbols. Runtime status is produced by `intel_pxp_tee.c`.
