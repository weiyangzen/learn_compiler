# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.h

## Purpose

This header declares the DCN 3.1.6 resource-pool interface. It lets higher-level display-core code request a DCN316 `struct resource_pool`, lets implementation code downcast the embedded base resource pool to the DCN316 wrapper type, and exposes the DCN316 DML IP parameter object.

## Important APIs and Data Structures

- `TO_DCN316_RES_POOL(pool)` recovers `struct dcn316_resource_pool *` from the embedded `base` member.
- `extern struct _vcs_dpi_ip_params_st dcn3_16_ip` declares the DML IP parameters for DCN316.
- `struct dcn316_resource_pool` wraps `struct resource_pool base` and adds no additional fields.
- `dcn316_create_resource_pool(const struct dc_init_data *init_data, struct dc *dc)` is the exported resource-pool factory.

## Control Flow

There is no executable control flow in the header. The intended lifecycle is: display-core initialization calls `dcn316_create_resource_pool()`, stores the abstract `struct resource_pool *`, and later the DCN316 destroy path uses `TO_DCN316_RES_POOL()` to recover the concrete allocation for teardown.

## Dependencies

The header includes `core_types.h`, which provides the core DC type declarations needed by the wrapper structure and factory signature. It also relies on the surrounding kernel-style include environment for `container_of`.

## Integration Points

The public factory is the main integration point with display-core initialization. The `dcn3_16_ip` declaration connects the resource layer to the DML hardware model. The downcast macro is used by the implementation when the abstract resource pool must be destroyed as a DCN316 allocation.

## Risks

- The wrapper assumes `base` remains the embedded resource pool used throughout DC. Reordering or changing this structure would require checking every `TO_DCN316_RES_POOL()` use.
- Passing a non-DCN316 `struct resource_pool` to `TO_DCN316_RES_POOL()` would produce an invalid concrete pointer.
- If `dcn3_16_ip` is not provided by the linked build, construction code that references it will fail to link.

## Test and Build Signals

The key build signals are clean inclusion from `dcn316_resource.c`, successful type checking of `dcn316_create_resource_pool()`, and link-time resolution of `dcn3_16_ip`. Runtime validation is indirect: a DCN316 resource pool can be allocated, exposed as `struct resource_pool`, and safely downcast during destruction.
