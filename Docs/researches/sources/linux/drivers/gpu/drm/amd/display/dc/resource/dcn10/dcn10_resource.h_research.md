# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn10/dcn10_resource.h

## Purpose
`dcn10_resource.h` declares the public DCN10 resource-pool interface and helper functions shared with other DCN/DC code.

## Important APIs and Data Structures
- `TO_DCN10_RES_POOL(pool)` converts a generic `struct resource_pool *` to `struct dcn10_resource_pool *`.
- External DML bounding boxes: `dcn1_0_ip` and `dcn1_0_soc`.
- `struct dcn10_resource_pool` embeds `struct resource_pool base`.
- `dcn10_create_resource_pool(init_data, dc)` constructs a DCN10 resource pool.
- `dcn10_find_first_free_match_stream_enc_for_link()` selects an available stream encoder for a link.
- `dcn10_get_vstartup_for_pipe()` exposes the pipe DLG VSTARTUP value.
- `dcn10_get_default_tiling_info()` initializes default DCN/GFX9 tiling metadata.

## Control Flow
This header has no executable flow. It provides declarations for DCN10 initialization and for resource callbacks or helpers that other modules can call after construction.

## Dependencies
It includes `core_types.h` and `dml/dcn10/dcn10_fpu.h`, because DCN10 resources expose DML IP/SOC structures. It forward-declares `struct dc`, `struct resource_pool`, and `_vcs_dpi_display_pipe_params_st`.

## Integration Points
- Included by `dcn10_resource.c`.
- Used by DC initialization for DCN10 resource construction.
- Connects resource code to DML bounding box symbols and generic resource-pool abstractions.
- Helper declarations support stream encoder selection and tiling/VSTARTUP callbacks.

## Risks
- The `container_of` macro depends on `struct dcn10_resource_pool` embedding `base` as the intended generic pool member.
- Pulling in `dcn10_fpu.h` at the public header level can increase sensitivity to FPU/DML type availability and include ordering.
- External DML symbols must be defined exactly once elsewhere in the build.

## Test/Build Signals
- Compile-time signals include include-order/type errors involving DML FPU headers and DC core types.
- Link-time signals verify the constructor, helper functions, and external DML bounding boxes are resolved.
