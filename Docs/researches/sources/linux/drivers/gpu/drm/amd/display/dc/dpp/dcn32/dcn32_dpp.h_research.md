# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn32/dcn32_dpp.h

## Purpose
This header declares the DCN3.2 DPP constructor and SPL line-buffer partition helper while reusing the DCN3 DPP register and object definitions. It is a small generation adapter contract.

## Important APIs and Data Structures
- `dpp32_construct` takes a `struct dcn3_dpp`, context, instance, and DCN3 register metadata.
- `dscl32_spl_calc_lb_num_partitions` exposes the SPL partition calculation API using `struct spl_scaler_data`.
- The header includes `dcn20/dcn20_dpp.h` and `dcn30/dcn30_dpp.h`, so no new DCN3.2 object structure is introduced.

## Control Flow
- Resource code includes this header to construct DCN3.2 DPP instances using the DCN3 base object layout.
- DCN3.5 includes this header indirectly and calls `dpp32_construct` before overriding DCN3.5-specific behavior.

## Dependencies
- Depends on DCN3 DPP types for register metadata and base object layout.
- Depends on common scaler and line-buffer types declared in the display core headers.

## Integration Points
- Used by `dcn32_dpp.c` and by later-generation code that derives from DCN3.2 behavior.
- The constructor signature is the ABI between resource construction and the DCN3.2 DPP implementation.
- SPL partition helper is callable by code that needs line-buffer capacity calculation outside the classic `struct scaler_data` path.

## Risks
- Because the header reuses DCN3 structures, any DCN3.2-only register divergence must be handled elsewhere; adding incompatible fields here would ripple into consumers.
- Signature drift between this header and implementation immediately breaks builds.
- SPL and non-SPL calculation behavior can diverge if only one API is updated.

## Test and Build Signals
- Successful AMD DC build validates the constructor and SPL helper prototypes.
- Runtime signal is successful DCN3.2 DPP construction and line-buffer validation under SPL-enabled and SPL-disabled configurations.
