# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_dpmm/dml2_dpmm_dcn4.h

## Purpose
`dml2_dpmm_dcn4.h` declares the DCN-family DPM and watermark mapping functions used by the DML2 DPMM factory.

## Important APIs/Data Structures
- Declares `dpmm_dcn3_map_mode_to_soc_dpm()`, `dpmm_dcn4_map_mode_to_soc_dpm()`, `dpmm_dcn4_map_watermarks()`, and `dpmm_dcn42_map_watermarks()`.
- All APIs operate on DPMM in/out parameter bundles from `dml2_internal_shared_types.h`.

## Control Flow
No control flow is implemented in this header. It exposes architecture-specific mapping callbacks implemented in `dml2_dpmm_dcn4.c`.

## Dependencies
It includes `dml2_internal_shared_types.h` for DPMM parameter structures and programming/result types.

## Integration Points
`dml2_dpmm_factory.c` assigns these functions to `struct dml2_dpmm_instance` according to `dml2_project_id`. The top-level programming path invokes them after core mode support/programming.

## Risks
- Despite the filename, it also declares a DCN3 mapping function, so project naming must be checked at the factory level.
- Adding new watermark or DPM variants requires updates here and in the factory.

## Test/Build Signals
Build coverage should ensure the declarations match the implementation. Factory tests should verify the expected function is selected for DCN40, stage2, auto-DRR/SVP, and DCN42 projects.
