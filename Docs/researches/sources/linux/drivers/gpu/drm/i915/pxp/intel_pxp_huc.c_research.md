# Research: sources/linux/drivers/gpu/drm/i915/pxp/intel_pxp_huc.c

## Purpose
Sends a PXP stream command to GSC firmware to load and authenticate HuC firmware through the TEE transport.

## Important APIs/data structures
Exports `intel_pxp_huc_load_and_auth()`. Uses `pxp43_start_huc_auth_in`, `pxp43_huc_auth_out`, HuC firmware object DMA address, client/fence IDs, and `intel_pxp_tee_stream_message()`.

## Control flow
The function validates `pxp` and bound component, gets the HuC firmware DMA address, fills an API 4.3 HuC auth command, sends it as a stream message, and accepts either success or `PXP_STATUS_OP_NOT_PERMITTED` for already-loaded HuC after resume.

## Dependencies
Depends on GEM region DMA helpers, GT/HuC state, PXP TEE stream messaging, and API 4.3 command definitions.

## Integration points
Called from the TEE component bind path when HuC is loaded by GSC and the UC configuration requires HuC.

## Risks
Requires a bound TEE component and mapped stream command object. Non-success firmware statuses other than already-loaded are treated as protocol errors.

## Test/build signals
Errors appear as `-ENODEV`, stream send failures, or `-EPROTO` with firmware status logging.
