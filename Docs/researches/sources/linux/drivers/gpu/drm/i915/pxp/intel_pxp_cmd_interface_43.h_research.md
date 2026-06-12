# Research: sources/linux/drivers/gpu/drm/i915/pxp/intel_pxp_cmd_interface_43.h

## Purpose
Defines PXP firmware command packet formats and limits for API 4.3, especially GSC-CS session creation and HuC authentication commands.

## Important APIs/data structures
Defines command IDs for HuC auth and init session, `PXP43_MAX_HECI_INOUT_SIZE`, `PXP43_HUC_AUTH_INOUT_SIZE`, HuC auth input/output structures, and `pxp43_create_arb_in/out`. Session header stream bits encode valid, app type, and app/session ID.

## Control flow
No runtime control flow is in the header. Backend modules fill these packed messages and send them over GSC-CS or stream transport.

## Dependencies
Includes Linux types and common PXP command header definitions.

## Integration points
Used by `intel_pxp_gsccs.c` for API 4.3 init-session messages and by `intel_pxp_huc.c` for HuC load/auth messages.

## Risks
HECI packet size constants drive allocation and bounds checks in the GSC-CS backend. Any firmware ABI change must preserve packed layout or update all producers.

## Test/build signals
ABI problems appear as firmware command status errors, invalid GSC reply sizes, or backend `-ENOSPC` checks for messages exceeding the defined limits.
