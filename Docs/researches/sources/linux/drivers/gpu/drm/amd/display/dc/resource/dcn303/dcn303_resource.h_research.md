# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn303/dcn303_resource.h

## Purpose

This header exposes the DCN 3.0.3 resource-pool interface. It publishes the DML IP and SoC bounding-box globals plus the factory and bandwidth update hook needed by display-core initialization and clock/bandwidth code.

## Important APIs and Data Structures

- `extern struct _vcs_dpi_ip_params_st dcn3_03_ip` is the mutable DML IP table for DCN303.
- `extern struct _vcs_dpi_soc_bounding_box_st dcn3_03_soc` is the mutable DML SoC bounding box for DCN303.
- `dcn303_create_resource_pool(const struct dc_init_data *init_data, struct dc *dc)` creates the resource pool.
- `dcn303_update_bw_bounding_box(struct dc *dc, struct clk_bw_params *bw_params)` refreshes bandwidth-related DML data.

## Control Flow

The header has no runtime control flow. It is a declaration boundary between ASIC selection/clock code and the DCN303 resource implementation.

## Dependencies

It includes `core_types.h` for DC core type declarations and relies on DML structure definitions being supplied in compilation units that define or deeply inspect the extern objects.

## Integration Points

The factory is consumed by DC initialization for the matching ASIC, while the bounding-box update function is intended for clock/bandwidth update paths. The extern DML globals are shared with `dcn303_resource.c` and DML setup.

## Risks

Mutable global DML tables require careful initialization ordering. The header deliberately exposes no DCN303-specific pool wrapper, so private state cannot be added without changing the allocation model in the C implementation and any downcast assumptions.

## Test and Build Signals

Compilation should verify prototype and type visibility. Link tests should catch missing global DML tables or function definitions. Integration tests should confirm callers can construct and destroy a DCN303 pool through the generic `struct resource_pool` interface.
