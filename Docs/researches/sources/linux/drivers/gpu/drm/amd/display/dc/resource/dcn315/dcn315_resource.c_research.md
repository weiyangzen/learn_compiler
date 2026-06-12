# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c

## Purpose

This file builds the AMD Display Core resource pool for DCN 3.1.5 hardware. It maps DCN315 register offsets and masks into hardware block constructors, declares the resource and display capabilities exposed through `struct dc`, installs the `resource_funcs` dispatch table, and exports `dcn315_create_resource_pool()` as the allocation entry point.

The file is a board-generation glue layer rather than a standalone algorithm module. Its main job is to instantiate common DCN 3.0/3.1 display objects with DCN315-specific register tables, capability constants, IRQ service, DML bandwidth hooks, and DET/CRB allocation policy.

## Important APIs and Data Structures

- `dcn315_create_resource_pool(const struct dc_init_data *init_data, struct dc *dc)` allocates a `struct dcn315_resource_pool`, calls `dcn315_resource_construct()`, and returns `&pool->base` on success.
- `dcn315_resource_construct(uint8_t num_virtual_links, struct dc *dc, struct dcn315_resource_pool *pool)` is the central initializer. It fills `dc->caps`, `dc->debug`, `dc->check_config`, `dc->cap_funcs`, `pool->base.res_cap`, `pool->base.funcs`, and all resource arrays.
- `dcn315_resource_destruct()` and `dcn315_destroy_resource_pool()` release resources created directly or through the common `resource_construct()` helper.
- `dcn315_populate_dml_pipes_from_context()` adapts a `dc_state` into DML `display_e2e_pipe_params_st` records and applies DCN315-specific DET/CRB sizing.
- `dcn315_update_bw_bounding_box()` wraps the FPU implementation `dcn315_update_bw_bounding_box_fpu()` between `DC_FP_START()` and `DC_FP_END()`.
- `dcn315_res_pool_funcs` wires the resource pool into the display core through callbacks for validation, pipe allocation, DML population, DSC assignment, link encoder assignment, panel defaults, power profile, and bandwidth bounding-box updates.
- `res_cap_dcn31` describes a four-pipe resource topology: four timing generators, OPPs, and video planes; five audio, stream encoder, DDC, DIG link encoder, and PLL instances; four HPO DP stream encoders; two HPO DP link encoders; one DWB; sixteen VMIDs; two MPC 3D LUTs; and three DSCs.
- `plane_cap`, `debug_defaults_drv`, `config_defaults`, and `panel_config_defaults` provide static policy defaults for plane formats, scaling limits, debug flags, fast updates, PSR, Replay, and eDP link-rate optimization.

The file also contains many static register-table structures for BIOS scratch registers, clock sources, ABM, audio, VPG, AFMT, APG, stream/link encoders, HPO DP, DPP, OPP, AUX/I2C, DWB, MMHUBBUB, DSC, MPC, OPTC, HUBP, HUBBUB, DCCG, HWSEQ, VMID, and DIO.

## Control Flow

Resource construction starts with BIOS register hookup and capability assignment. `dcn315_resource_construct()` sets `ctx->dc_bios->regs`, binds `pool->base.res_cap` and `pool->base.funcs`, sets pipe counts, enables 4-to-1 MPC, populates public `dc->caps`, reads VBIOS LTTPR capability bits if available, applies production-driver debug defaults, and initializes VM helper state for sixteen VMIDs.

The constructor then creates resources in dependency order:

1. Five combo PHY PLL clock sources plus the DP DTO clock source.
2. DCCG through `dccg31_create()`.
3. DCN315 IRQ service through `dal_irq_service_dcn315_create()`.
4. HUBBUB and DIO.
5. Per-pipe HUBP and DPP objects.
6. OPP and timing generator objects.
7. DMUB PSR and Replay objects.
8. Per-pipe ABM objects.
9. MPC and DSC objects.
10. DWB and MMHUBBUB writeback objects.
11. AUX and I2C engines.
12. Common resource construction for audio, stream encoders, HPO stream/link encoders, virtual encoders, HW sequencer, and MPC LUT resources.

Any allocation failure jumps to `create_fail`, calls `dcn315_resource_destruct()`, and returns false. Successful construction initializes the DCN31 hardware sequencer, publishes plane capabilities for each available plane, sets ODM combine capability, installs `cap_funcs`, and mirrors `dcn3_15_ip.max_num_dpp` into `dc->dcn_ip->max_num_dpp`.

The DML path first delegates common pipe conversion to `dcn31x_populate_dml_pipes_from_context()`. It then forces immediate flip support, clears unbounded request mode, copies vertical front porch, sets DCC rate, zeros DCC fractions, and fills DSC input bpc from timing color depth. For a narrow dual-stream eDP scenario with no scaling and no MPO transition, `allow_pixel_rate_crb()` enables an asymmetric CRB policy: it estimates DET segments needed for p-state support, reserves a minimum number of segments, spreads remaining segments across pipes, clamps to a two-pipe split maximum, rounds split allocations to even segment counts, and converts segment counts to KB for DML.

Single-pipe cases get extra DET policy. Small dual-plane surfaces can reduce the DET allocation to one quarter of usable DET. Non-video surfaces up to 5120 pixels wide and below the non-ODM pixel-rate limit can force a 192 KB DET size and enable unbounded requests to avoid unwanted pipe split pressure.

## Dependencies

The file includes shared DC headers (`dc.h`, `resource.h`, `core`-style service headers through includes), DCN20/DCN30/DCN31 resource and hardware block headers, DCE clock/audio/AUX/I2C/HWSEQ headers, DMUB ABM/PSR/Replay headers, DML headers, VM helper headers, link encoder configuration, DCN315 register offset/mask headers, and DPCS 4.2.2 register headers.

Important external functions and objects used by this file include DCN31 constructors (`dccg31_create`, `dcn31_hubbub_construct`, `dcn31_hubp_construct`, `dcn31_dpp_construct`, `dcn31_opp_create`, `dcn31_timing_generator_create`, `dcn31_mpc_create`, `dcn31_hpo_dp_stream_encoder_construct`, `dcn31_hpo_dp_link_encoder_construct`), common DCN20/DCN30 resource helpers, DML/FPU helpers (`dcn315_update_bw_bounding_box_fpu`, `dcn315_update_soc_for_wm_a`, `dcn31x_populate_dml_pipes_from_context`), and allocation/destruction helpers such as `kzalloc_obj`, `kfree`, `dc_3dlut_func_release`, and `dc_transfer_func_release`.

## Integration Points

`dcn315_create_resource_pool()` is the exported integration point called by higher-level DC initialization. The returned `struct resource_pool` exposes `dcn315_res_pool_funcs`, which is how the rest of DC calls back into this file for bandwidth validation setup, DML pipe population, resource destruction, panel defaults, power profile selection, and link encoder lifecycle operations.

The constructor mutates `struct dc` directly by setting capabilities, debug defaults, check configuration, color pipeline capability bits, LTTPR flags, max planes, ODM limits, and DML/IP limits. It also registers BIOS scratch register definitions through `ctx->dc_bios->regs`.

The file integrates with common resource construction through `resource_construct()` and `res_create_funcs`, supplying DCN315-specific stream encoder creation and shared DCN31 HPO/audio/HWSEQ creation callbacks.

## Risks

- The file relies on long static register tables and macro-expanded register initialization. A register offset, instance count, or mask mismatch can create hardware-specific failures that are hard to catch through normal unit testing.
- Construction has many staged allocations. Destruction must stay aligned with the constructor and common `resource_construct()` ownership rules, or partial-construction failures can leak or double-free resources.
- The asymmetric CRB path in `dcn315_populate_dml_pipes_from_context()` is highly policy-sensitive. It is gated to dual-stream eDP with no scaling and no MPO, but mistakes in those gates can affect p-state switching, underflow behavior, or pipe split decisions.
- The DET allocation policy uses integer segment arithmetic, even rounding for split cases, and explicit caps. Off-by-one segment changes can alter DML validation outcomes.
- Several important bandwidth functions are FPU wrappers. Calling them outside `DC_FP_START()`/`DC_FP_END()` would violate the driver’s FPU-use discipline.

## Test and Build Signals

Useful build signals are successful compilation of this translation unit with the DCN315 register headers and all referenced DCN31/DCN30/DCN20 constructors visible. Warnings around unused register entries, incompatible function-pointer assignments in `dcn315_res_pool_funcs`, or missing symbols such as `dcn315_update_bw_bounding_box_fpu` indicate integration drift.

Runtime signals include successful `dcn315_create_resource_pool()` completion, absence of `dm_error()` messages from staged resource allocation, correct detection of VBIOS LTTPR capability, stable DML validation for immediate flips and DSC streams, and no underflow or p-state transition regressions in the dual-stream eDP CRB path. Failure cleanup is exercised when any clock source, DCCG, IRQ service, HUBBUB, DIO, pipe block, DSC, writeback block, AUX/I2C engine, or common resource construction step fails.
