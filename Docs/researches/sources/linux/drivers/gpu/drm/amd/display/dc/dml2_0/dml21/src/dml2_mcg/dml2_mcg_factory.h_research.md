# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_mcg/dml2_mcg_factory.h

## Purpose
`dml2_mcg_factory.h` declares the factory API for creating memory clock generator instances.

## Important APIs/Data Structures
- Declares `dml2_mcg_create(enum dml2_project_id project_id, struct dml2_mcg_instance *out)`.
- Uses DML2 internal instance definitions and top-level project IDs.

## Control Flow
No runtime control flow is implemented here. Project dispatch occurs in `dml2_mcg_factory.c`.

## Dependencies
It includes `dml2_internal_shared_types.h` and `dml_top_types.h`.

## Integration Points
Included by initialization code that needs the MCG builder before DPMM maps display requirements to SoC clocks.

## Risks
- The factory result must be checked by callers; unsupported projects leave no usable callback.
- Header changes have broad impact on DML2 setup code.

## Test/Build Signals
Compile and link against `dml2_mcg_create` validate the API. Behavioral tests should cover supported project dispatch and null output handling.
