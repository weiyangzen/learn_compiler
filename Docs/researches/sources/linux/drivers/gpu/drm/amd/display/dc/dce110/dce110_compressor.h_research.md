# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce110/dce110_compressor.h

## Purpose
- Declares the DCE110 compressor private object, factory/destructor, FBC APIs, and LPT-related API prototypes.
- Defines the conversion helper and register-offset structure used by the compressor implementation.

## Important APIs/Data Structures
- `TO_DCE110_COMPRESSOR()` converts a generic `struct compressor` to `struct dce110_compressor`.
- `struct dce110_compressor_reg_offsets` stores DCP and DMIF register offsets for the selected pipe.
- `struct dce110_compressor` embeds `struct compressor` and carries current offsets.
- Public APIs include `dce110_compressor_create()`, `dce110_compressor_construct()`, `dce110_compressor_destroy()`, FBC power/enable/disable/state/address/invalidation helpers, and LPT helper declarations.

## Control Flow
- This header has no runtime execution.
- Resource code creates a generic compressor through `dce110_compressor_create()` or initializes embedded storage with `dce110_compressor_construct()`, then uses the base function table.

## Dependencies
- Includes `../inc/compressor.h` for the generic compressor interface, options, compression parameters, and context types.
- The implementation depends on DCE/GMC register headers, but those are intentionally not exposed here.

## Integration Points
- Used by DCE110 resource construction and any code that needs direct FBC helper declarations.
- Provides the type contract for `dce110_compressor.c` and the generic compressor function-table integration.

## Risks
- LPT functions are declared here but not implemented in the paired C file; direct callers must ensure definitions are linked from another source or avoid those APIs.
- The conversion macro assumes the base object is embedded exactly as declared.
- Register offset storage is mutable and tied to the most recent programmed instance.

## Test/Build Signals
- Compile success checks API consistency for compressor users.
- Link success is important for any direct callers of the declared LPT helpers.
- Runtime validation comes from creating the compressor, invoking base callbacks, and observing correct FBC hardware state.
