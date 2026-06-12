# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn20/dcn20_resource.c

## Purpose

This file builds the DCN 2.0 display resource pool for Navi-class AMD display hardware. It defines register tables, hardware block factories, resource-pool lifecycle, stream/resource mapping, DSC allocation, pipe split/merge policy, writeback arbitration setup, and bandwidth validation hooks used by the common DC resource manager.

## Important APIs/Data Structures

- `dcn20_create_resource_pool()` is the external constructor. It allocates `struct dcn20_resource_pool`, calls `dcn20_resource_construct()`, and returns the embedded `struct resource_pool`.
- `dcn20_res_pool_funcs` is the main integration vtable. It wires DC core callbacks for bandwidth validation, stream add/remove, DSC handling, DML population, secondary pipe acquisition, pipe release, writeback arbitration, and tiling defaults.
- `res_cap_nv10`, `res_cap_nv14`, `plane_cap`, `debug_defaults_drv`, and `config_defaults` encode ASIC limits and default policy.
- Register/shift/mask tables cover clock sources, ABM, audio, stream/link encoders, AUX/I2C, DPP/IPP/OPP, HUBP/HUBBUB, MPC, OTG, DCCG, DSC, DWB, MMHUBBUB, VMID, DMCU, and HWSEQ blocks.
- Factory functions such as `dcn20_dpp_create()`, `dcn20_hubp_create()`, `dcn20_mpc_create()`, `dcn20_hubbub_create()`, `dcn20_dsc_create()`, `dcn20_link_encoder_create()`, and `dcn20_stream_encoder_create()` allocate concrete DCN objects and bind them to these tables.
- `dcn20_acquire_dsc()`, `dcn20_release_dsc()`, `dcn20_validate_dsc()`, `dcn20_split_stream_for_odm()`, `dcn20_split_stream_for_mpc()`, and `dcn20_validate_apply_pipe_split_flags()` are the key topology-management helpers.

## Control Flow

- Construction starts in `dcn20_create_resource_pool()`, then `dcn20_resource_construct()` selects NV10/NV14 caps from ASIC revision, sets DC caps and color capabilities, initializes VM helper state, creates clock sources, DCCG, DMCU, ABM, SMU hooks, DML bounding boxes, IRQ service, per-pipe HUBP/IPP/DPP resources, AUX/I2C engines, OPPs, timing generators, MPC, HUBBUB, DIO, DSCs, DWB, and MMHUBBUB.
- After local resources are ready, `resource_construct()` creates shared link/audio/stream resources through `res_create_funcs`, then `dcn20_hw_sequencer_construct()` attaches the DCN2 hardware sequencer.
- Failure paths branch to `create_fail`, call `dcn20_resource_destruct()`, and free resources in roughly reverse ownership order.
- Stream add flow uses `dcn20_add_stream_to_ctx()`: map pool resources, map PHY clock resources, acquire DSC if the timing requests DSC, then build pixel-clock and bit-depth/clamping parameters.
- Validation flow allocates DML pipe parameters in `dcn20_validate_bandwidth()`, enters the FPU guard, and delegates to FPU validation. The fast path `dcn20_fast_validate_bw()` merges stale split pipes, populates DML pipes, gets a voltage level, applies split decisions, performs ODM/MPC splits, validates DSC configuration, and reports the selected voltage level.
- Pipe splitting uses previous state to prefer stable pipe assignments. ODM splits duplicate stream resources and may acquire an additional DSC; MPC splits duplicate plane resources and build scaling params on both slices.

## Dependencies

- DC core types and resource helpers from `core_types.h`, `resource.h`, `dcn10_resource.h`, `dce110_resource.h`, and shared functions such as `resource_map_pool_resources()`, `resource_build_scaling_params()`, and `resource_construct()`.
- DCN2 hardware block constructors from included headers for DPP, IPP, OPP, HUBP, HUBBUB, MPC, OTG, DSC, DIO, DCCG, DWB, MMHUBBUB, DMCU, ABM, AUX, I2C, audio, and clock sources.
- DML/FPU helpers from DCN2 display-mode code, including bounding-box patching, watermark range setup, pipe population, and bandwidth validation.
- BIOS and ASIC metadata through `dc_context`, `dc_bios`, `asic_id.hw_internal_rev`, and firmware information such as OEM I2C.
- PP/SMU callbacks for Navi clock and watermark-range information.

## Integration Points

- `dcn20_res_pool_funcs` is consumed by generic DC resource code when streams are added, removed, validated, or converted into hardware pipe state.
- `dcn20_create_resource_pool()` is the ASIC-specific entry selected by higher-level DC initialization for DCN 2.0 hardware.
- DML integration happens through `dml_init_instance()`, DML pipe population, voltage validation, and bandwidth/writeback calculations.
- Link integration happens through link encoder creation, AUX/I2C engines, DIO creation, stream encoder creation, and `dcn10_find_first_free_match_stream_enc_for_link`.
- HW sequencer integration happens through `dcn20_hwseq_create()` and `dcn20_hw_sequencer_construct()`.
- Runtime capability queries enter through `cap_funcs.get_dcc_compression_cap`, which delegates to HUBBUB.

## Risks

- Resource construction has many allocation steps and several arrays sized by resource caps. A mismatch between caps, register tables, and loop bounds can produce NULL dereferences or leaked partially constructed blocks.
- DSC allocation is stateful in `res_ctx->is_dsc_acquired`. Incorrect release on stream removal or pipe merge can leak DSC ownership or reassign a compressor unexpectedly.
- Pipe split and merge logic mutates linked `top_pipe`/`bottom_pipe` and `prev_odm_pipe`/`next_odm_pipe` chains. A stale pointer can corrupt topology across validation attempts.
- Bandwidth validation relies on FPU-guarded DML calls. Missing `DC_FP_START()`/`DC_FP_END()` around new FPU work would violate the kernel display FPU contract.
- ASIC revision branches select different caps and bounding boxes. New revisions need synchronized changes to caps, DML IP/SOC tables, and SMU clock handling.
- Workarounds such as NV12 power-gating disablement and DEDCN20-305 behavior are hardware-sensitive and easy to regress if generalized.

## Test/Build Signals

- Build signal: this file must compile with the DCN2 register macros, DML FPU helpers, and all hardware block constructors referenced by its include set.
- Initialization signal: `dcn20_create_resource_pool()` should return a non-NULL pool and set expected counts for clock sources, pipes, MPCCs, timing generators, DSCs, AUX/I2C engines, DWB, and writeback MCIF blocks.
- Validation signal: modes using DSC, ODM combine, MPC split, multiple displays, writeback, and forced split debug flags should pass or fail through `dcn20_validate_bandwidth()` with stable pipe assignments.
- Cleanup signal: fault injection in any constructor step should hit `create_fail` and leave no dangling pool resources after `dcn20_resource_destruct()`.
- Runtime signal: DCC cap queries, OEM I2C creation, SMU watermark range programming, and NV12/NV14 ASIC-revision behavior are practical smoke points.
