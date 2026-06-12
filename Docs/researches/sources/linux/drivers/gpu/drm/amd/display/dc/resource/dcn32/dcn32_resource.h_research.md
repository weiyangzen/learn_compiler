# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.h

## Purpose

This header defines the public DCN 3.2 resource interface used by the AMD display core resource layer. It exposes resource-pool creation, panel-control creation, DML population and bandwidth hooks, SubVP/MALL helpers, pipe acquisition and release helpers, DET allocation policy entry points, and runtime register-list macros shared by DCN 3.2-family implementations.

It is a contract file rather than an implementation file. The file centralizes constants and prototypes needed by DCN 3.2, DCN 3.2.1, and related resource code.

## Important APIs/Data Structures

- `DCN3_2_*` constants define DET limits, MALL block geometry, SubVP limits, vmin display clock, and minimum SubVP DCFCLK.
- `TO_DCN32_RES_POOL(pool)` converts a generic `struct resource_pool *` to `struct dcn32_resource_pool *`.
- `extern struct _vcs_dpi_ip_params_st dcn3_2_ip` and `extern struct _vcs_dpi_soc_bounding_box_st dcn3_2_soc` expose DML IP and SoC bounding-box data.
- `struct subvp_high_refresh_list` and `struct subvp_active_margin_list` represent refresh-rate ranges with small fixed resolution allow lists.
- `struct dcn32_resource_pool` embeds the generic `struct resource_pool`.
- Public resource entry points include `dcn32_create_resource_pool`, `dcn32_panel_cntl_create`, `dcn32_validate_bandwidth`, `dcn32_populate_dml_pipes_from_context`, and `dcn32_calculate_wm_and_dlg`.
- SubVP/MALL helpers include `dcn32_add_phantom_pipes`, `dcn32_helper_calculate_mall_bytes_for_cursor`, `dcn32_helper_calculate_num_ways_for_subvp`, `dcn32_merge_pipes_for_subvp`, `dcn32_subvp_in_use`, `dcn32_subvp_drr_admissable`, and `dcn32_subvp_vblank_admissable`.
- Runtime register macros such as `CS_COMMON_REG_LIST_DCN3_0_RI`, `ABM_DCN32_REG_LIST_RI`, `AUD_COMMON_REG_LIST_RI`, `SE_DCN32_REG_LIST_RI`, and related blocks expand register offset initializers using the `SRI_ARR`, `SR_ARR`, and `SRII_ARR_2` macro family expected by resource constructors.

## Control Flow

The header does not execute control flow directly. Instead, it defines the callable surface that resource constructors install into `struct resource_funcs`, and it provides macros expanded inside C files after `REG_STRUCT` and register-offset macros are defined.

The exported control-flow responsibilities are:

- create a DCN 3.2 resource pool;
- populate DML pipe structures from a `dc_state`;
- validate bandwidth and calculate watermarks;
- acquire, split, merge, or release pipe resources;
- decide SubVP eligibility and compute supporting MALL/DET parameters;
- patch DML ODM policy and minimum DCFCLK policy from context.

## Dependencies

The header depends directly on `core_types.h` for core display structs such as `struct dc`, `struct dc_state`, `struct resource_pool`, `struct pipe_ctx`, and stream/plane types. Its register-list macros depend on register initializer macros being defined by including C files.

It also names DML types such as `display_e2e_pipe_params_st`, `_vcs_dpi_ip_params_st`, and `_vcs_dpi_soc_bounding_box_st`, so users must include this header in a context where those display-mode-library types are visible through the AMD display include graph.

## Integration Points

- DCN 3.2-family resource C files include this header to wire common helpers into their `resource_funcs`.
- DCN 3.2.1 uses the constants and helper prototypes for SubVP, MALL, DET, and DML2 configuration.
- Register-list macros are consumed by resource constructors that define concrete register tables for clock sources, ABM, audio, VPG, AFMT, APG, stream encoders, AUX/HPD, link encoders, HPO DP, DPP, OPP, OPTC, HUBP, HUBBUB, DCCG, and writeback blocks.
- Color-processing integration is visible through post-blend 3D LUT acquire/release functions.

## Risks

- The header exposes many architecture-specific constants. A mismatched constant, especially for DET segment size, MALL block geometry, or SubVP limits, can create bandwidth-validation or cache-allocation errors in all consumers.
- Register-list macros rely on naming conventions and external macro definitions. A register rename or missing base-index macro produces compile failures or incorrect offsets.
- Several prototypes accept mutable `dc_state`, `resource_context`, and `pipe_ctx` objects; callers must maintain pipe topology invariants outside this header.
- SubVP and FPO-related policy functions are declared together, so feature-specific changes need careful coordination with DML and resource function table users.

## Test/Build Signals

- A successful build should resolve every declared function through corresponding C implementations in the DCN 3.2-family resource files.
- Compile-time failures around `REG_STRUCT`, `SRI_ARR`, `SR_ARR`, or register names usually indicate register-list macro integration issues.
- Functional validation should exercise multi-display SubVP, DRR/vblank, cursor MALL allocation, DET override, ODM policy, and pipe split/merge paths, because those are the main behavioral surfaces declared here.
