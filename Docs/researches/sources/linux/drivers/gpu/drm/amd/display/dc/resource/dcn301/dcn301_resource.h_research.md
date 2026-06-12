# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.h

## Purpose

This header declares the public DCN 3.0.1 resource-pool interface. It exposes the SoC/IP bounding-box globals used by Display Mode Library setup, defines the DCN301 pool wrapper type, and declares the factory used by display-core initialization to create a resource pool for the matching ASIC.

## Important APIs and Data Structures

- `extern struct _vcs_dpi_ip_params_st dcn3_01_ip` exposes the DCN 3.0.1 DML IP capability table.
- `extern struct _vcs_dpi_soc_bounding_box_st dcn3_01_soc` exposes the DCN 3.0.1 DML SoC bounding box.
- `struct dcn301_resource_pool` wraps `struct resource_pool base`; this lets the implementation downcast through its local `TO_DCN301_RES_POOL` macro while returning the generic base to the rest of DC.
- `dcn301_create_resource_pool(const struct dc_init_data *init_data, struct dc *dc)` is the only declared factory.

## Control Flow

There is no executable control flow in the header. It supports the C implementation by making the resource-pool factory and bounding-box globals visible to initialization code and related resource modules.

## Dependencies

The header includes `core_types.h` for `struct dc_init_data` and core DC type declarations. It forward-declares `struct dc`, `struct resource_pool`, and `struct _vcs_dpi_display_pipe_params_st`, although the display-pipe forward declaration is not directly consumed by the declarations in this header.

## Integration Points

Higher-level ASIC selection code calls `dcn301_create_resource_pool()` and receives a generic `struct resource_pool *`. DML and bandwidth code integrate through `dcn3_01_ip` and `dcn3_01_soc`, whose storage is defined outside this header and mutated by the C implementation during bounding-box setup.

## Risks

The exported DML globals are mutable process-wide data, so any resource construction code that patches them must account for initialization ordering and repeated bring-up. The wrapper struct contains only `base`, so any future DCN301-private fields require synchronized updates to allocation, downcast, and destructor code.

## Test and Build Signals

Header build coverage should verify include-guard uniqueness, the availability of `core_types.h`, and consistency between the declared factory and its C definition. Link coverage should catch missing definitions of `dcn3_01_ip`, `dcn3_01_soc`, or `dcn301_create_resource_pool()`.
