# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn21/dcn21_resource.h

## Purpose

This header exposes the DCN 2.1 resource-pool constructor, pool wrapper, DML bounding-box globals, and fast bandwidth-validation helper. It is the public interface needed by DC initialization and shared DCN2-derived code.

## Important APIs/Data Structures

- `TO_DCN21_RES_POOL(pool)` converts a generic `struct resource_pool *` into `struct dcn21_resource_pool *`.
- `struct dcn21_resource_pool` embeds `struct resource_pool base` and adds no private fields.
- `extern struct _vcs_dpi_ip_params_st dcn2_1_ip` and `extern struct _vcs_dpi_soc_bounding_box_st dcn2_1_soc` publish the DCN21 DML tables.
- `dcn21_create_resource_pool()` constructs the resource pool for DCN21 hardware.
- `dcn21_fast_validate_bw()` exposes the DCN21 fast bandwidth validation path, including `allow_self_refresh_only` control.

## Control Flow

- ASIC initialization calls `dcn21_create_resource_pool()` and then uses the returned generic pool through installed callbacks.
- Bandwidth validation normally enters through the resource callback, but FPU validation code can call `dcn21_fast_validate_bw()` directly with preallocated DML pipe storage and output slots for pipe count, split origins, and voltage level.
- Destruction is hidden behind the resource callback and uses `TO_DCN21_RES_POOL` internally.

## Dependencies

- Includes `core_types.h` for Display Core structures and callback types.
- Depends on DML types for the external IP/SOC bounding boxes and `display_e2e_pipe_params_st`.
- Depends on DC validation types including `struct dc`, `struct dc_state`, `enum dc_validate_mode`, and pipe-split tracking arrays.
- The implementation relies on DCN20 shared declarations, but this header keeps its own surface narrow.

## Integration Points

- DCN21 resource construction is selected by higher-level ASIC dispatch code through this header.
- DML/FPU code integrates through `dcn21_fast_validate_bw()` and the mutable `dcn2_1_ip`/`dcn2_1_soc` globals.
- The generic resource framework uses the embedded `resource_pool` layout and callback table installed by the C file.

## Risks

- `dcn21_fast_validate_bw()` exposes internal validation mechanics; callers must provide correctly sized pipe arrays and split tracking buffers.
- `dcn2_1_ip` is patched during construction based on pipe fuses, so treating it as immutable static data would be wrong.
- Adding fields to `struct dcn21_resource_pool` is layout-compatible with `container_of`, but destructor and constructor code must initialize and release them explicitly.

## Test/Build Signals

- Build signal: prototypes here must match `dcn21_resource.c` and all FPU-side callers.
- Validation signal: direct and callback-mediated bandwidth validation should agree on pipe count and voltage-level outcomes.
- Runtime signal: pool destruction through the generic callback should recover the concrete type using `TO_DCN21_RES_POOL` without layout issues.
