# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_dc_resource_mgmt.h

## Purpose

This header declares the DML-to-DC pipe resource mapping entry point.

## Important APIs/Data Structures

- `dml2_map_dc_pipes()` updates a `struct dc_state` pipe topology based on a DML display configuration, DML-to-DC mapping metadata, and an optional existing state.
- Forward declarations cover `struct dml2_context`, `struct dml2_dml_to_dc_pipe_mapping`, and `struct dml_display_cfg_st`.

## Control Flow

The header has no runtime control flow. Its comment describes the intended flow: use DML outputs such as ODM mode and DPP-per-surface to create DC pipe linkage.

## Dependencies

It includes `dml2_dc_types.h`, which exposes Display Core resource, stream, plane, DSC, clock-manager, and state-private types.

## Integration Points

Wrapper or DC integration code includes this header to call `dml2_map_dc_pipes()` after DML has produced a supported display configuration. The implementation mutates `dc_state` and uses mapping information maintained by DML wrappers.

## Risks

The entry point has a broad mutation surface and returns only a boolean. Callers must provide a mapping table consistent with the display config and `dc_state`; otherwise the implementation can assert or produce invalid pipe topology. The optional `existing_state` affects pipe reuse and transition minimization.

## Test/Build Signals

Build success verifies that external DC types are visible. Functional tests should call `dml2_map_dc_pipes()` for representative pipe-split transitions and verify both the boolean result and the resulting DC pipe tree.
