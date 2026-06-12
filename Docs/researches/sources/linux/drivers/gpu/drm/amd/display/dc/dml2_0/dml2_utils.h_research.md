# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_utils.h

## Purpose
This header declares DML2.0 utility APIs used by the wrapper, phantom-pipe logic, and resource-programming code.

## Important APIs and data structures
- DML array-copy helpers for timing, plane, surface, and output configuration.
- Clock and watermark helpers including `dml2_copy_clocks_to_dc_state()`, `dml2_extract_watermark_set()`, and `dml2_extract_writeback_wm()`.
- Pipe/resource helpers including `dml2_helper_find_dml_pipe_idx_by_stream_id()`, `dml2_calculate_rq_and_dlg_params()`, `dml2_apply_det_buffer_allocation_policy()`, and `dml2_verify_det_buffer_configuration()`.
- Additional declared resource APIs, such as `dml2_dc_construct_pipes()`, `dml2_predict_pipe_split()`, and `dml2_build_mapped_resource()`, represent broader DML2 resource-management integration.

## Control flow
No executable flow is present. The comments document intended sequencing: DML mode programming produces support information, resource mapping constructs pipes, then RQ/DLG parameters and DET policy are applied.

## Dependencies
The header includes `os_types.h` and `dml2_dc_types.h`, and relies on externally visible definitions for DC resource, DML display, watermark, and writeback types.

## Integration points
`dml2_wrapper_fpu.c` consumes most of these declarations during validation. `dml2_mall_phantom.c` uses the DML pipe lookup. Translation and register calculation code use the shared DML/DC type contracts.

## Risks
Some prototypes describe functions implemented outside `dml2_utils.c` or not in this subset, so link coverage depends on additional resource-management files. The API exposes mutable state broadly, making call order important.

## Test/build signals
Compile and link success are key. Runtime signals include successful full validation with resource mapping enabled, correct clock/watermark propagation, and no DET allocation overflow after recalculation.
