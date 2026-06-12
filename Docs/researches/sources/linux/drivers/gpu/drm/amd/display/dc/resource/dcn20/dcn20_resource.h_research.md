# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn20/dcn20_resource.h

## Purpose

This header publishes the DCN 2.0 resource-pool interface to other AMD Display Core modules. It exposes the pool wrapper type, DML bounding-box globals, hardware-block factory helpers, validation helpers, DSC and pipe topology utilities, and stream/resource lifecycle entry points implemented by `dcn20_resource.c`.

## Important APIs/Data Structures

- `TO_DCN20_RES_POOL(pool)` converts a generic `struct resource_pool *` back to `struct dcn20_resource_pool *`.
- `struct dcn20_resource_pool` embeds `struct resource_pool base`; no extra fields are added for DCN 2.0.
- External DML tables include `dcn2_0_ip`, `dcn2_0_nv14_ip`, `dcn2_0_soc`, `dcn2_0_nv14_soc`, and `dcn2_0_nv12_soc`.
- Resource creation APIs include `dcn20_create_resource_pool()`, `dcn20_link_encoder_create()`, `dcn20_stream_encoder_create()`, `dcn20_hwseq_create()`, and per-block factories for DPP, IPP, OPP, AUX, I2C, DSC, HUBP, timing generator, MPC, HUBBUB, DWB, and MMHUBBUB.
- Validation/topology APIs include `dcn20_validate_bandwidth()`, `dcn20_fast_validate_bw()`, `dcn20_validate_apply_pipe_split_flags()`, `dcn20_merge_pipes_for_validate()`, `dcn20_split_stream_for_mpc()`, `dcn20_split_stream_for_odm()`, `dcn20_find_secondary_pipe()`, and `dcn20_acquire_free_pipe_for_layer()`.
- DSC and stream APIs include `dcn20_acquire_dsc()`, `dcn20_release_dsc()`, `dcn20_validate_dsc()`, `dcn20_add_stream_to_ctx()`, `dcn20_add_dsc_to_stream_resource()`, `dcn20_remove_stream_from_ctx()`, and `dcn20_build_mapped_resource()`.

## Control Flow

- Consumers call `dcn20_create_resource_pool()` during DC initialization to obtain a generic resource pool with DCN2-specific callbacks installed.
- Generic resource code can invoke helper declarations here when a later ASIC generation reuses DCN2 behavior, such as DCN2.1 or DCN3 calling DCN2 stream, DSC, pipe split, DWB, or bandwidth helpers.
- The header intentionally exposes both high-level validation entry points and lower-level block factories, allowing derivative resource files to compose their own pools while reusing DCN2 pieces.
- `dcn20_build_pipe_pix_clk_params()` and `dcn20_build_mapped_resource()` provide the shared path from mapped stream/pipe state to clock and output hardware parameters.

## Dependencies

- Includes `core_types.h` for DC object, pipe, stream, resource, and hardware block declarations.
- Includes `dml/dcn20/dcn20_fpu.h`, which makes DCN2 FPU/DML types available to users of the header.
- Depends on resource-manager types such as `struct dc`, `struct dc_state`, `struct resource_pool`, `struct pipe_ctx`, `struct resource_context`, `display_e2e_pipe_params_st`, `enum dc_status`, and `enum dc_validate_mode`.
- Depends on hardware abstraction types for link encoders, stream encoders, DSC, DPP, IPP, OPP, HUBP, HUBBUB, MPC, timing generators, AUX, I2C, and clock sources.

## Integration Points

- DCN201, DCN21, and DCN30 resource files reuse many of these declarations rather than duplicating DCN2 common logic.
- Generic DC resource code integrates with this header through `struct resource_pool` and callback functions installed by the C file.
- DML/FPU integration is exposed through the bounding-box externs and bandwidth/pipe-population helper declarations.
- Link and stream encoder setup integrates through exported factory functions that accept `dc_context`, BIOS, and encoder init data.

## Risks

- Because the header exposes many concrete helpers, derivative ASIC files can accidentally depend on DCN2 assumptions such as pipe counts, DSC mapping, or register table shapes.
- Changes to function signatures here require coordinated updates across all DCN2-derived resource implementations.
- The DML externs are mutable global structures in practice; callers must understand that resource construction patches them based on ASIC revision and runtime clock data.
- The include of `dcn20_fpu.h` widens compile dependencies and can expose FPU-only declarations to non-FPU code paths.

## Test/Build Signals

- Build signal: all DCN20, DCN201, DCN21, and DCN30 resource files should continue compiling after changes to this header.
- Link signal: exported prototypes must match definitions in `dcn20_resource.c`; mismatches surface as compile errors before runtime.
- Reuse signal: derivative ASIC files should be checked for expected use of shared helpers after any behavioral change, especially validation, DSC, writeback, and pipe splitting.
- Runtime signal: successful resource-pool creation and bandwidth validation on DCN2-derived ASICs demonstrate that the shared API contract remains intact.
