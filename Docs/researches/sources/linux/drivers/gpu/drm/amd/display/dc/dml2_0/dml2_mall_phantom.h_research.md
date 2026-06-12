# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_mall_phantom.h

## Purpose
This header exposes the SubVP/MALL phantom-pipe interface used by DML2.0 validation and resource programming. It provides declarations for adding/removing phantom pipes, calculating MALL way requirements, and checking static schedulability.

## Important APIs and data structures
- `struct dml2_svp_helper_select_best_svp_candidate_params` packages a DC state, DML display configuration, DML mode support output, and selected stream index for candidate selection workflows.
- `dml2_helper_calculate_num_ways_for_subvp()` reports required MALL cache ways.
- `dml2_svp_add_phantom_pipe_to_dc_state()` and `dml2_svp_remove_all_phantom_pipes()` are the mutating lifecycle APIs.
- `dml2_svp_validate_static_schedulability()` and `dml2_svp_drr_schedulable()` expose timing feasibility checks.

## Control flow
The header has no executable flow beyond include guards. It forward-declares `struct dml2_context` and includes the DC/DML type headers needed for public signatures.

## Dependencies
It includes `dml2_dc_types.h` for DC-facing types and `display_mode_core_structs.h` for DML mode support and clock-change enums. Implementations are in `dml2_mall_phantom.c`.

## Integration points
Callers in the DML2 wrapper and utilities use this header to add phantom resources before rerunning DML, remove them when they are no longer valid, and validate SubVP timing combinations after mode support. The callback requirements are defined indirectly through `struct dml2_configuration_options` in `dml2_wrapper.h`.

## Risks
The API accepts mutable `dc_state` pointers and relies on the caller to provide a fully initialized `dml2_context` with SubVP callbacks. Misordered calls can leave phantom resources in a partially created state.

## Test/build signals
Compile success verifies that the public prototypes match the implementation and downstream call sites. Runtime signals are successful SubVP validation paths and balanced add/remove behavior without orphaned phantom planes or streams.
