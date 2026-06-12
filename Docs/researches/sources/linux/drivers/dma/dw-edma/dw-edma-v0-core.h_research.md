# Research: sources/linux/drivers/dma/dw-edma/dw-edma-v0-core.h

## Purpose
- Declares the backend registration entry point for the DesignWare eDMA v0 core implementation.
- Provides the minimal private interface needed by the common eDMA core to select this backend.

## Important APIs/Data Structures
- The sole exported declaration is `void dw_edma_v0_core_register(struct dw_edma *dw);`.
- Includes `<linux/dma/edma.h>` so callers have the `struct dw_edma` declaration path they need.

## Control Flow
- No runtime logic exists in the header itself.
- Its only role in control flow is enabling `dw-edma-core.c` to call the registration function during probe and populate `dw->core`.

## Dependencies
- Depends on the public eDMA header and the implementation in `dw-edma-v0-core.c`.
- Assumes the caller has already allocated and initialized the top-level `struct dw_edma`.

## Integration Points
- Included by the common core implementation to switch from transport-level probe into backend-specific hardware ops.
- Acts as the compile-time boundary for the eDMA v0 backend.

## Risks
- Small but important: mismatched declaration signatures here would break probe-time backend registration.
- Because the file is intentionally minimal, any future backend init parameters would require synchronized updates in both caller and implementation.

## Test/Build Signals
- Primary signal is that `dw-edma-core.c` compiles and links against `dw-edma-v0-core.c`.
- Runtime verification is indirect through successful probe of non-HDMA map formats.
