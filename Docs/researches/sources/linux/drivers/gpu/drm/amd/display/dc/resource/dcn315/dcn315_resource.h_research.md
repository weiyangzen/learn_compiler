# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.h

## Purpose

This header declares the public DCN 3.1.5 resource-pool interface used by the display core and by the DCN315 implementation file. It exposes the resource pool wrapper type, the downcast macro from `struct resource_pool`, the external DML IP parameter object, and the factory function that creates a DCN315 resource pool.

## Important APIs and Data Structures

- `TO_DCN315_RES_POOL(pool)` converts a `struct resource_pool *` or embedded `base` pointer back to `struct dcn315_resource_pool *` using `container_of`.
- `extern struct _vcs_dpi_ip_params_st dcn3_15_ip` declares the DCN315 DML IP parameter block used by the C file to align `dc->dcn_ip` with the hardware model.
- `struct dcn315_resource_pool` embeds `struct resource_pool base`; it adds no extra fields in this header.
- `dcn315_create_resource_pool(const struct dc_init_data *init_data, struct dc *dc)` is the allocation and construction entry point exported by the DCN315 resource implementation.

## Control Flow

The header does not implement control flow. Its declarations support this flow in the C implementation: higher-level DC initialization calls `dcn315_create_resource_pool()`, receives a `struct resource_pool *`, and later the destroy callback can use `TO_DCN315_RES_POOL()` to recover the concrete wrapper for DCN315-specific teardown.

## Dependencies

The only direct include is `core_types.h`, which supplies declarations for core display types used in the prototypes and embedded `struct resource_pool`. The header also depends on `container_of` being available through the surrounding kernel/core include environment.

## Integration Points

The file is the contract between DCN315 resource construction and other display-core code. Any caller that only needs the abstract `resource_pool` uses `dcn315_create_resource_pool()`. Code that needs the concrete pool during destruction or internal handling uses `TO_DCN315_RES_POOL()`.

The `dcn3_15_ip` declaration links this resource header to the DML model for DCN315. The C file reads from that object while setting DC IP limits.

## Risks

- Because `struct dcn315_resource_pool` is just a wrapper around `struct resource_pool`, all DCN315-specific state must either live in `base` or in file-static/global data. Adding fields later would require auditing allocation, zeroing, and downcast usage.
- `TO_DCN315_RES_POOL()` assumes the passed pointer is the embedded `base` member of a real `struct dcn315_resource_pool`. Passing another generation’s resource pool would produce invalid memory access.
- The external `dcn3_15_ip` must be defined exactly once elsewhere in the build; otherwise linking fails or DCN315 construction cannot synchronize DML limits.

## Test and Build Signals

Primary build signals are successful inclusion from `dcn315_resource.c`, a valid definition of `dcn3_15_ip`, and no type mismatch for `dcn315_create_resource_pool()`. Runtime evidence is indirect: a DCN315 resource pool can be created, returned as `struct resource_pool *`, and later destroyed through callbacks that downcast it correctly.
