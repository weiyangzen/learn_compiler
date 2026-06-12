# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.h

## Purpose

This header declares the DCN 3.1.4 resource-pool interface. It exposes DML IP/SoC bounding-box globals, defines the DCN314 resource-pool wrapper and downcast macro, declares the DCN314 bandwidth validator, and declares the resource factory.

## Important APIs and Data Structures

- `extern struct _vcs_dpi_ip_params_st dcn3_14_ip` exposes the DML IP table for DCN314.
- `extern struct _vcs_dpi_soc_bounding_box_st dcn3_14_soc` exposes the DML SoC bounding box.
- `TO_DCN314_RES_POOL(pool)` downcasts a generic `struct resource_pool` to `struct dcn314_resource_pool`.
- `struct dcn314_resource_pool` embeds `struct resource_pool base`.
- `dcn314_validate_bandwidth(struct dc *dc, struct dc_state *context, enum dc_validate_mode validate_mode)` is the generation-specific validation hook.
- `dcn314_create_resource_pool(const struct dc_init_data *init_data, struct dc *dc)` constructs the resource pool.

## Control Flow

The header has no runtime control flow. It defines the public compile-time contract that `dcn314_resource.c` implements and that higher-level DC initialization or callback tables consume.

## Dependencies

It includes `core_types.h` for DC core structures and enum declarations. The downcast macro relies on `container_of` from the surrounding kernel/DC include environment.

## Integration Points

ASIC selection code uses the factory to obtain a generic `struct resource_pool`. The validation function is installed in the resource function table and may also be referenced directly by adjacent DCN resource code. The DML globals integrate with DCN314 DML initialization and bounding-box update paths.

## Risks

The downcast macro is only valid for pools allocated as `struct dcn314_resource_pool`; using it on a plain `struct resource_pool` would corrupt teardown. The DML globals are mutable and must stay synchronized with constructor-time capability settings. Because this header exposes only validation and creation, any reuse of deeper DCN314 helpers requires adding declarations deliberately.

## Test and Build Signals

Compilation should verify factory and validator signatures against their definitions and resource function table use. Link tests should catch missing `dcn3_14_ip`, `dcn3_14_soc`, `dcn314_validate_bandwidth()`, or `dcn314_create_resource_pool()`. Integration tests should confirm that the returned base pointer can be destroyed through the callback table without downcast errors.
