# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c

## Purpose

This file constructs and tears down the DCN 3.5 display resource pool. It binds DCN 3.5 register tables, block factories, capability defaults, debug defaults, bandwidth-validation hooks, DML/DML2 configuration, panel defaults, and resource function callbacks into the AMD display core resource framework.

## Important APIs/Data Structures

- `res_cap_dcn35` declares 4 timing generators, 4 OPPs, 4 video planes, 5 audio/stream encoders, 5 DIG link encoders, 4 HPO DP stream encoders, 2 HPO DP link encoders, 4 PLLs, 1 DWB, 5 DDC engines, 16 VMIDs, 2 MPC 3D LUTs, and 4 DSCs.
- `plane_cap` describes universal DCN planes with ARGB/NV12/FP16/P010 support and format-specific downscale factors.
- `debug_defaults_drv` enables DML2 by default and sets DCN 3.5 power, clock, memory low-power, root clock optimization, HPO, Z-state, IPS, ODM, timeout, and panel policy defaults.
- `panel_config_defaults` sets PSR/replay policy and eDP link-rate optimization defaults.
- `res_create_funcs` provides common resource callbacks for straps, audio, stream encoders, HPO DP encoders, and HWSeq.
- `dcn35_res_pool_funcs` installs DCN 3.5 resource operations, including DML2 bandwidth validation, link encoder assignment/unassignment, DML pipe population through FPU code, panel defaults, DPIA preferred-engine mapping, DET buffer sizing, and encoder-switch state updates.
- Public or externally declared functions include `dcn35_patch_unknown_plane_state`, `dcn35_update_bw_bounding_box`, and `dcn35_create_resource_pool`.

## Control Flow

`dcn35_create_resource_pool` allocates `struct dcn35_resource_pool`, calls `dcn35_resource_construct`, returns the embedded base pool on success, and frees on failure.

`dcn35_resource_construct` initializes BIOS, clock-source, ABM, DCCG, and power-gate register tables; enables 4-to-1 MPC; sets resource caps and function callbacks; programs DC caps, color caps, LTTPR caps, production debug defaults, fine-grain clock-gating defaults, and VM helper state. It then creates clock sources, initializes legacy DML as a temporary dependency for DML2, creates DCCG and PG control, IRQ service, HUBBUB, DIO, HUBPs, DPPs, OPPs, timing generators, PSR, Replay, ABM, MPC, DSCs, DWB, MMHUBBUB, AUX and I2C engines, and USB4 DPIA count.

After common `resource_construct`, it calls `dcn35_hw_sequencer_construct`, installs plane caps and capability callbacks, updates `dc->dcn_ip->max_num_dpp`, and configures DML2 options such as pipe count, native SoC bounding-box construction, ODM display-clock minimization, windowed MPO ODM, common callbacks, FPO callback, DET segment sizing, override DET size, and SDPIF request limit. Failures jump to `create_fail`, destruct partial resources, and return false.

`dcn35_validate_bandwidth` calls `dml2_validate` with either DC-power or normal DML2 context based on `context->power_source`. In programming mode it also calls `dcn35_decide_zstate_support`.

`dcn35_patch_unknown_plane_state` sets unknown plane gfxversion to `DcGfxVersion9` before delegating to the DCN20 patch routine. `populate_dml_pipes_from_context_fpu` and `dcn35_update_bw_bounding_box` wrap FPU-only DML calls in `DC_FP_START`/`DC_FP_END`.

`dcn35_resource_destruct` releases created resources, including replay and power-gate control in addition to common display blocks.

## Dependencies

This file includes DCN31/DCN35 init headers, resource framework headers, DML2 wrapper, DCN20/30/31/32 shared resources, DCN35 block headers, DCE clock/audio/HWSeq/AUX/I2C helpers, DMUB ABM/PSR/Replay, DCN35 DWB/MMHUBBUB, register offset/mask headers for DCN 3.5, NBIO, MMHUB, VMID, private DC state, and link encoder config.

It reuses DCN32 helpers for constants and some common callbacks, DCN31 helpers for panel and minimal link encoder behavior, and DCN35 FPU helpers for DML pipe population, bounding-box updates, and zstate decisions.

## Integration Points

- The generic resource manager enters through `dcn35_create_resource_pool`.
- DML2 is the primary validation path via `dcn35_validate_bandwidth`.
- Link encoder configuration integrates through `link_enc_cfg_link_encs_assign`, `link_enc_cfg_link_enc_unassign`, minimal link encoders, and `dcn35_get_preferred_eng_id_dpia`.
- Panel defaults integrate through `get_panel_config_defaults`.
- Power-management integration is visible through PG control, replay, zstate/IPS caps, root clock optimization defaults, fine-grain clock gating, and DML2 power-source selection.
- USB4/DPIA support is surfaced through `pool->base.usb4_dpia_count` and preferred DIG engine mapping.
- Common resource construction still handles audio, stream encoders, HPO encoders, virtual encoders, HWSeq, and LUT objects through `resource_construct`.

## Risks

- DML2 validation depends on initialized `context->bw_ctx.dml2` or `dml2_dc_power_source`; invalid context pointers would surface as validation failures or crashes.
- The file initializes both legacy DML and DML2 options. The legacy DML use is marked temporary, so future removal must preserve constructors that still read legacy DML IP fields.
- Many power-management defaults are hardcoded. Wrong defaults can affect boot display, idle entry, clock gating, zstate, IPS, or replay behavior.
- `dcn35_get_preferred_eng_id_dpia` indexes a fixed four-entry table; callers must pass a valid DPIA index.
- Resource teardown is broad and manual. Constructor changes must be mirrored in `dcn35_resource_destruct`.
- `dcn35_link_encoder_create` can leak the allocated encoder if `enc_init_data->hpd_source` is out of range after allocation, because it returns null without freeing in that branch.

## Test/Build Signals

- Build signals include successful expansion of DCN 3.5 register macros, availability of DML2 wrapper APIs, and matching `struct resource_funcs` fields.
- Runtime smoke signals are successful resource-pool creation, DML2 validation returning `DC_OK` for supported modes, and no create-fail cleanup during display initialization.
- Feature validation should cover DC and AC power-source validation, zstate decisions in programming mode, replay/PSR construction, DPIA link assignment, panel defaults, AUX/I2C creation, HPO DP paths, DSC paths, DWB/MMHUBBUB fine-grain clock gating, and DML pipe population.
