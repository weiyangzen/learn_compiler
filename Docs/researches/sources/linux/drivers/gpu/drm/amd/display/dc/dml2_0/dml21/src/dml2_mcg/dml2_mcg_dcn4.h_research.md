# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_mcg/dml2_mcg_dcn4.h

## Purpose
`dml2_mcg_dcn4.h` declares the DCN4 MCG minimum clock table builder and an apparent unit-test entry point.

## Important APIs/Data Structures
- Declares `mcg_dcn4_build_min_clock_table(struct dml2_mcg_build_min_clock_table_params_in_out *in_out)`.
- Declares `mcg_dcn4_unit_test(void)`, though no implementation is present in the listed source file.

## Control Flow
No runtime control flow is implemented here. The declaration is used by the MCG factory to assign a build callback.

## Dependencies
It includes `dml2_internal_shared_types.h` for MCG parameter bundles and instance-facing types.

## Integration Points
`dml2_mcg_factory.c` includes this header and maps DCN4-family project IDs to `mcg_dcn4_build_min_clock_table`.

## Risks
- The declared `mcg_dcn4_unit_test()` can cause link issues if referenced without an implementation elsewhere.
- Header consumers need the factory mapping to know when this DCN4 builder applies.

## Test/Build Signals
Compile checks validate the builder declaration. A link-time signal would occur if `mcg_dcn4_unit_test()` is called without a definition in the broader build.
