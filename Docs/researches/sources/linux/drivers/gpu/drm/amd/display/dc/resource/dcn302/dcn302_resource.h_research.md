# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.h

## Purpose

This header declares the public resource-pool and bandwidth-bounding-box interface for DCN 3.0.2. It is intentionally small: the implementation stores all object construction details in the C file and exposes only DML globals plus the resource factory and clock/bandwidth update hook.

## Important APIs and Data Structures

- `extern struct _vcs_dpi_ip_params_st dcn3_02_ip` exposes the DCN302 DML IP parameters.
- `extern struct _vcs_dpi_soc_bounding_box_st dcn3_02_soc` exposes the DCN302 DML SoC bounding box.
- `dcn302_create_resource_pool(const struct dc_init_data *init_data, struct dc *dc)` allocates and initializes a `struct resource_pool`.
- `dcn302_update_bw_bounding_box(struct dc *dc, struct clk_bw_params *bw_params)` refreshes DML bandwidth limits from clock/bandwidth parameters.

## Control Flow

The header has no executable flow. It defines the compile-time contract used by ASIC selection and clock/bandwidth update callers.

## Dependencies

It includes `core_types.h`, which supplies DC core type declarations used in the prototypes. The file relies on complete definitions of the DML structures being visible to C files that include the relevant DML headers.

## Integration Points

The factory integrates with DC initialization, and the update hook integrates with clock-manager or bandwidth-update paths that need to repatch DML limits. The two extern globals are shared with the C implementation and DML setup.

## Risks

Because the bounding-box globals are mutable, callers must treat them as resource-initialization state rather than immutable constants. Prototype changes must stay synchronized with the resource function table and the C implementation.

## Test and Build Signals

Compilation should verify that `struct dc_init_data`, `struct dc`, and `struct clk_bw_params` are visible through included core headers. Link tests should catch missing definitions for `dcn3_02_ip`, `dcn3_02_soc`, the factory, or the bounding-box update function.
