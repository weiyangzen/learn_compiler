# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_mcg/dml2_mcg_dcn42.h

## Purpose
`dml2_mcg_dcn42.h` declares the DCN42-specific MCG minimum clock table builder.

## Important APIs/Data Structures
- Declares `mcg_dcn42_build_min_clock_table(struct dml2_mcg_build_min_clock_table_params_in_out *in_out)`.
- Uses the MCG parameter bundle from DML2 internal shared types.

## Control Flow
No control flow is implemented in the header.

## Dependencies
It includes `dml2_internal_shared_types.h`.

## Integration Points
`dml2_mcg_factory.c` uses this declaration to assign the DCN42 builder callback.

## Risks
- Signature drift would break DCN42 factory wiring and any direct call sites.
- The header has a narrow scope; any additional DCN42 MCG callbacks require coordinated updates here and in the factory.

## Test/Build Signals
Successful build confirms the declaration matches `dml2_mcg_dcn42.c`. Runtime validation is through DCN42 min clock table construction.
