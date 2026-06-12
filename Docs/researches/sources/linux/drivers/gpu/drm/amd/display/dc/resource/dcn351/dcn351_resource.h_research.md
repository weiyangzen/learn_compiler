# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.h

## Purpose

This header declares the public DCN 3.5.1 resource-pool interface. It lets the Display Core family-selection code create a DCN351 `struct resource_pool` while hiding the implementation details in `dcn351_resource.c`.

## Important APIs and Data Structures

`struct dcn351_resource_pool` embeds `struct resource_pool base`; this keeps DCN351-specific allocation type information while allowing callers to treat the object as a generic resource pool. `TO_DCN351_RES_POOL(pool)` converts a base `struct resource_pool *` back to the containing DCN351 pool with `container_of()`.

The header declares two external DML data objects, `dcn3_51_ip` and `dcn3_51_soc`, representing IP parameters and SoC bounding-box data for DCN351 display-mode calculations. It also declares `dcn351_create_resource_pool(const struct dc_init_data *init_data, struct dc *dc)`, the family-specific factory used by Display Core initialization.

## Control Flow

There is no executable control flow in this header. At compile time it provides the declarations needed by selection code and by `dcn351_resource.c`. At runtime, callers invoke `dcn351_create_resource_pool()`, receive the embedded base resource pool, and later destroy it through the pool's callback table.

## Dependencies

The header includes `core_types.h` for `struct resource_pool`, `struct dc_init_data`, `struct dc`, and related Display Core types. It relies on the Linux kernel `container_of()` macro being available through the included type headers.

## Integration Points

The factory declaration integrates DCN351 with the broader AMDGPU DC resource-family dispatch. The external DML bounding-box declarations integrate this resource family with display-mode validation and bandwidth modeling code compiled elsewhere.

## Risks

The header is intentionally narrow, so most risk is ABI/API drift: if `struct resource_pool` layout, DML data object names, or the create-function signature changes, both the factory implementation and family-selection caller must be updated together. Because `TO_DCN351_RES_POOL()` assumes the incoming pointer is the embedded `base`, misuse with another resource family would produce invalid container access.

## Test and Build Signals

Successful build signals include clean compilation of users of `dcn351_create_resource_pool()` and resolution of `dcn3_51_ip`/`dcn3_51_soc` at link time. Runtime confirmation is indirect: DC initialization for a DCN351 ASIC should create a resource pool, and later destruction should dispatch through the callback table installed by the C file.
