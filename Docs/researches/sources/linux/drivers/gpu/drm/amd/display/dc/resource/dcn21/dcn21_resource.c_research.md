# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn21/dcn21_resource.c

## Purpose

This file implements the DCN 2.1 resource pool, including Renoir-style APU display resources. It adapts DCN2 common behavior with DCN21 register tables, pipe-fuse handling, DMCU/DMUB choices, APU-specific capabilities, bandwidth validation tweaks for self-refresh and memory-clock switching, and DCN21 hardware construction.

## Important APIs/Data Structures

- `dcn21_create_resource_pool()` is the exported constructor for a DCN21 resource pool.
- `dcn21_res_pool_funcs` is the callback table used by DC core. It installs DCN21 validation, DML pipe population, link/panel creation, bandwidth bounding-box updates, panel defaults, and many reused DCN20 helpers.
- `res_cap_rn`, `plane_cap`, `debug_defaults_drv`, `config_defaults`, and `panel_config_defaults` encode resource limits and default behavior.
- `dcn2_1_ip` and `dcn2_1_soc` are external DML tables updated during construction and bandwidth-bound updates.
- `read_pipe_fuses()` reads `CC_DC_PIPE_DIS`; construction skips disabled hardware pipe instances and compacts live resources into pool arrays.
- `dcn21_fast_validate_bw()` and `dcn21_validate_bandwidth()` are the key validation entry points, adding self-refresh preference and MPO/ODM constraints on top of DCN20 split logic.

## Control Flow

- Construction begins in `dcn21_resource_construct()`: read pipe fuses, set BIOS register tables and resource callbacks, configure caps including APU and DMCUB support, create clock sources, DCCG, optional DMCU or DMUB PSR, ABM, and PP/SMU hooks.
- Pipe fuses reduce `dcn2_1_ip.max_num_dpp` and `max_num_otg`; `dml_init_instance()` then initializes DML for `DML_PROJECT_DCN21`.
- The live-pipe loop skips fused-off hardware instances while filling compact pool slots for HUBP, IPP, DPP, OPP, and timing generator resources. It then creates AUX/I2C engines, MPC, HUBBUB, DIO, DSCs, DWB, and MMHUBBUB.
- Shared resources are created by `resource_construct()` through `res_create_funcs`, followed by `dcn21_hw_sequencer_construct()`, plane caps, ODM combine cap, and cap function setup.
- Validation merges stale splits, populates DML pipes, first tries allowing self-refresh plus MCLK switch, optionally falls back to self-refresh only, applies DCN20 split policy, rejects windowed MPO with ODM, creates ODM/MPC split pipes, validates DSCs, and returns a voltage level.
- `dcn21_patch_unknown_plane_state()` enables DCC metadata defaults when debug forces DCC, then delegates to DCN20 unknown-plane patching.

## Dependencies

- DCN20 helpers for DSC, stream add/remove, pipe splitting, pipe release, DWB/MMHUBBUB creation, writeback DML population, MCIF arbitration, tiling defaults, and unknown-plane handling.
- DCN21 hardware constructors and register macro headers for DIO, DPP, DCCG, HUBP, HUBBUB, MPC, OPP, OTG, DSC, DMCU, AUX/I2C, ABM, PSR, and IRQ service.
- DML/FPU functions such as `dcn21_validate_bandwidth_fp()`, `dcn21_populate_dml_pipes_from_context()`, and `dcn21_update_bw_bounding_box_fpu()`.
- BIOS, ASIC context, pipe-fuse register access, and optional DMCU/DMUB configuration from `dc_context` and `dc->config`.
- PP/SMU hooks via `dcn21_pp_smu_create()` and `dm_pp_get_funcs()`.

## Integration Points

- Higher-level DC initialization selects `dcn21_create_resource_pool()` for DCN21 hardware.
- Generic resource code enters through `dcn21_res_pool_funcs`, while link code uses `dcn21_link_encoder_create()` and panel code uses `dcn21_panel_cntl_create()` plus default panel config.
- DML integration is updated dynamically based on pipe fuses, making DML pipe/OTG counts match active hardware.
- DMUB integration is used for PSR and ABM when DMCU is disabled; otherwise DMCU and legacy ABM paths are used.
- Bandwidth bounding-box updates are exposed through `.update_bw_bounding_box = dcn21_update_bw_bounding_box`.

## Risks

- `read_pipe_fuses()` compacts hardware instances into pool array indices. Bugs here can desynchronize pool index, hardware instance, DML pipe count, and MPCC count.
- Validation mutates DML policy for DRAM self-refresh/MCLK switching and can fall back to different voltage behavior. Small changes can affect p-state support and power behavior.
- DMCU vs DMUB object creation and destruction are conditional; adding features must preserve matching cleanup paths.
- The validation code forbids certain MPO+ODM combinations unless full-screen. Changes to windowed MPO support need corresponding validation and programming updates.
- Reused DCN20 pipe/DSC helpers carry DCN20 assumptions; DCN21-specific deviations must be handled locally.
- Pipe-fuse mutation of global `dcn2_1_ip` can be risky if multiple DC instances with different fuse states are ever considered.

## Test/Build Signals

- Build signal: DCN21-specific register macros and constructors must compile with the DCN20 helper API.
- Initialization signal: fused and unfused configurations should produce expected `pipe_count`, `mpcc_count`, `timing_generator_count`, and DML `max_num_dpp/max_num_otg`.
- Validation signal: modes exercising self-refresh, MCLK switching, DSC, ODM, MPC split, and MPO should pass through `dcn21_validate_bandwidth()` with expected success/failure.
- DMUB/DMCU signal: both `disable_dmcu` settings should create and destroy the correct PSR/ABM/DMCU objects.
- Runtime signal: panel defaults, link encoder creation across five PHYs, and DCC forced-debug patching are useful smoke checks.
