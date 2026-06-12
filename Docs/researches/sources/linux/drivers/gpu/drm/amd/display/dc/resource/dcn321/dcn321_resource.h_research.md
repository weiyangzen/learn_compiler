# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.h

## Purpose

This header declares the DCN 3.2.1 resource-pool type and public resource-pool creation entry point. It provides the small DCN 3.2.1-specific contract that pairs with `dcn321_resource.c`.

## Important APIs/Data Structures

- `TO_DCN321_RES_POOL(pool)` converts a generic `struct resource_pool *` into `struct dcn321_resource_pool *`.
- `extern struct _vcs_dpi_ip_params_st dcn3_21_ip` exposes the DCN 3.2.1 DML IP parameter block.
- `extern struct _vcs_dpi_soc_bounding_box_st dcn3_21_soc` exposes the DCN 3.2.1 DML SoC bounding-box block.
- `struct dcn321_resource_pool` embeds `struct resource_pool base`, matching the generic resource-pool inheritance pattern used by AMD display resource code.
- `dcn321_create_resource_pool` is the only public constructor declared by this file.

## Control Flow

This file has no executable control flow. Its constructor declaration is implemented in `dcn321_resource.c`, where allocation, resource construction, and failure cleanup occur.

At compile time, consumers include this header to:

- cast a base resource pool back to DCN 3.2.1 type;
- reference DCN 3.2.1 DML IP and SoC parameters;
- call the DCN 3.2.1 resource-pool constructor.

## Dependencies

The header includes `core_types.h`, which supplies `struct resource_pool`, `struct dc_init_data`, and `struct dc`. It also names DML data structures for IP and SoC bounding-box definitions through extern declarations.

## Integration Points

- Display core initialization can call `dcn321_create_resource_pool` to obtain the generic `struct resource_pool *`.
- `dcn321_resource.c` uses `TO_DCN321_RES_POOL` in its destroy path.
- DML initialization code in the paired implementation consumes `dcn3_21_ip` and `dcn3_21_soc`.
- Because the embedded field is named `base`, generic resource code can operate on DCN 3.2.1 resources without knowing the derived type.

## Risks

- The header is intentionally thin, so most behavioral risk lives in the paired C file. The main risk here is ABI/shape mismatch: changing the embedded `base` field or cast macro would break destructor and generic resource integration.
- The extern DML symbols must be defined exactly once elsewhere in the build. Missing or mismatched definitions will fail linkage.
- Any consumer using `TO_DCN321_RES_POOL` must pass a valid `resource_pool` embedded in `struct dcn321_resource_pool`.

## Test/Build Signals

- A successful build should resolve `dcn321_create_resource_pool`, `dcn3_21_ip`, and `dcn3_21_soc`.
- Compile failures around `container_of` or `struct resource_pool` indicate include or type-shape problems.
- Runtime validation is indirect: successful DCN 3.2.1 resource-pool creation and destruction confirm that the public constructor and cast contract are aligned with the implementation.
