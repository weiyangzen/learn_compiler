# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.c

## Purpose

This file constructs the AMD Display Core resource pool for DCN 3.2 hardware. It maps DCN32 register blocks into hardware object constructors, sets hardware and policy capabilities on `struct dc`, configures DML/DML2 integration, handles pipe harvesting, implements DCN32-specific DML pipe population, and provides helpers for SubVP phantom pipes, MALL/CAB sizing, 3D LUT acquisition, and secondary-pipe selection.

Compared with DCN315/DCN316 resource files, this file contains more policy code. It does not just instantiate common resources; it also participates in bandwidth validation selection between DML1 and DML2, SubVP cursor limitations, MALL way calculations, pipe-fuse-aware pool sizing, and topology-stable pipe allocation for windowed MPO/ODM.

## Important APIs and Data Structures

- `dcn32_create_resource_pool(const struct dc_init_data *init_data, struct dc *dc)` allocates the concrete `struct dcn32_resource_pool`, constructs it, and returns the embedded `struct resource_pool`.
- `dcn32_resource_construct()` initializes register tables, reads pipe fuses, sizes the pool, populates `struct dc` caps and debug defaults, creates all resource objects, initializes DML and DML2 options, and installs callback tables.
- `dcn32_resource_destruct()` and `dcn32_destroy_resource_pool()` release stream encoders, HPO encoders, DSCs, MPC, HUBBUB, DPP/IPP/HUBP, IRQ service, AUX/I2C, OPP, timing generators, writeback blocks, audio, clock sources, MPC LUT/shaper resources, ABM, PSR, DCCG, DIO, and OEM DDC service.
- `dcn32_validate_bandwidth()` selects DML2 or the local DML1 path, handles SubVP cursor fallback constraints, and retries validation when cursor support disables SubVP.
- `dcn32_populate_dml_pipes_from_context()` converts active pipe context into DML pipe parameters with DCN32-specific GPUVM, DCC, ODM, SubVP/MALL, DSC bpc, DET allocation, and DRAM clock-change policy.
- `dcn32_add_phantom_pipes()`, `dcn32_enable_phantom_stream()`, and `dcn32_enable_phantom_plane()` create SubVP phantom stream and plane state tied to an existing pipe.
- `dcn32_acquire_post_bldn_3dlut()` and `dcn32_release_post_bldn_3dlut()` manage acquisition flags and reset state for MPC post-blend 3D LUT resources.
- `dcn32_calculate_mall_ways_from_bytes()` converts byte requirements into MALL cache ways using cache line, way count, and maximum CAB allocation caps.
- `dcn32_calc_num_avail_chans_for_mall()` maps ASIC revision and memory channel count to available MALL channels.
- `dcn32_acquire_free_pipe_as_secondary_dpp_pipe()` and `dcn32_acquire_free_pipe_as_secondary_opp_head()` select and populate free pipes for secondary DPP and secondary OPP-head use while trying to minimize topology churn.
- `res_cap_dcn32` declares four timing generators, OPPs, video planes, DPP/HUBP paths, four DSCs, four MPC 3D LUTs, five audio/stream/DDC/PLL resources, four HPO stream encoders, two HPO link encoders, one DWB, and sixteen VMIDs.
- `dcn32_res_pool_funcs` is the callback table exposed through `pool->base.funcs`.

## Control Flow

`dcn32_resource_construct()` first initializes many register structures through local register macros using `ctx->dcn_reg_offsets`. It assigns BIOS register access, reads `CC_DC_PIPE_DIS` through `read_pipe_fuses()`, and reduces `num_pipes` when pipe instances are fused off. It asserts that pipe 0 and the full DCN block are not disabled, updates `dcn3_2_ip.max_num_dpp` and `max_num_otg`, and sets pool pipe/timing/MPCC counts from the harvested pipe count.

It then fills `dc->caps` and `dc->config`: cursor sizes, MALL/CAB sizing, SubVP timing margins, link capabilities, seamless ODM, max vtotal, color capabilities, pipe-context sync, DC mode clock-limit support, windowed MPO ODM, and HBR audio policy. It reads VBIOS LTTPR flags when possible, applies check/debug defaults for production driver environments, and initializes the VM helper.

Resource creation follows a staged sequence: five PLL clock sources and DP DTO, DCCG, DML instance, IRQ service, HUBBUB, DIO, then per-valid-pipe HUBP/DPP/OPP/TG/ABM using hardware instance indexes that skip fused pipes. It then creates PSR, MPC, four DSCs, DWB, MMHUBBUB, AUX/I2C engines, and common audio/HWSeq/stream/HPO/virtual/LUT resources through `resource_construct()`. The constructor initializes DCN32 hardware sequencer functions, publishes plane caps, creates an optional OEM DDC service from BIOS firmware info, and fills DML2 options including callback hooks, SubVP timing configuration, MALL configuration, DET segment sizing, and DC-power-limited options. Failure at any stage jumps to destructor cleanup.

Bandwidth validation uses `dcn32_validate_bandwidth()`. It first clears stale SubVP cursor limitations when possible. If `dc->debug.using_dml2` is set, it calls `dml2_validate()` with AC or DC power-source context; otherwise it calls `dml1_validate()`. For programming validation, it checks whether SubVP remains compatible with active cursor attributes. If not, it sets stream cursor SubVP limits, returns `DC_FAIL_HW_CURSOR_SUPPORT`, and retries validation with the updated limitation.

`dml1_validate()` allocates DML pipe records, resets some FreeSync and DRAM clock-change state, calls `dcn32_internal_validate_bw()` under FPU guards, calculates watermarks and DLG only for full programming validation, then applies DCN32 memory and DCF clock overrides.

`dcn32_populate_dml_pipes_from_context()` starts from `dcn20_populate_dml_pipes_from_context()`. It detects single-display SubVP cases so phantom pipes can mirror the main pipe ODM policy. For each active pipe it enables GPUVM, zeros DCC fraction, copies vertical front porch, computes ODM combine policy from current pipe topology, sets GPUVM page size, disables unbounded requests by default, sets line buffer depth, encodes SubVP/MALL usage for full programming validation, maps DSC input bpc, and increments pipe count. It then calls `dcn32_set_det_allocations()` and updates `dram_clock_change_requirement_final` based on firmware-based MCLK switching and SubVP use.

SubVP phantom creation makes a phantom stream from a reference stream, adjusts timing via `dcn32_set_phantom_stream_timing()`, creates phantom planes mirroring source plane attributes, trims the phantom clip rectangle to the phantom stream height, adds them to state, and rebuilds scaling parameters for new phantom pipes.

Secondary pipe acquisition prefers choices that avoid moving an existing pipe between MPC blending trees or OPP heads in one update. The free-pipe selection helpers first look for a pipe already associated with the current topology, then for pipes unused in the current context, then for safe fallback free pipes. Windowed MPO/ODM paths add checks to avoid stealing a pipe still used on the opposite ODM side.

## Dependencies

The file includes DC core/resource headers, DCN20/DCN30/DCN32 hardware headers, selected DCN31 HPO/APG/panel headers, DCE clock/audio/AUX/I2C/HWSEQ headers, DMUB ABM and PSR headers, DML1 and DML2 headers, VM helper and VMID headers, DC state private helpers, FPU helpers, DCN32 register offset/mask headers, and NBIO offset headers.

Important external dependencies visible through calls include DCN32 constructors (`dccg32_create`, `dcn32_hubbub_create`, `dcn32_mpc_create`, `dcn32_hubp_create`, `dcn32_dpp_create`, `dcn32_opp_create`, `dcn32_timing_generator_create`, `dcn32_link_encoder_create`, `dcn32_stream_encoder_create`, `dcn32_hpo_dp_link_encoder_create`, `dcn32_hwseq_create`), common resource helpers (`resource_construct`, `resource_build_scaling_params`, pipe-search helpers, DSC helpers), DML/FPU functions (`dml_init_instance`, `dcn32_internal_validate_bw`, `dcn32_calculate_wm_and_dlg_fpu`, `dcn32_update_bw_bounding_box_fpu`, `dcn32_set_det_allocations`), DML2 functions (`dml2_validate`, `dml2_reinit`, `resource_init_common_dml2_callbacks`), and DC state helpers for SubVP and phantom state.

## Integration Points

The exported factory `dcn32_create_resource_pool()` is the top-level integration point. The returned pool advertises `dcn32_res_pool_funcs`, which connects the DC core to DCN32 behavior for validation, watermark/DLG calculation, DML pipe population, pipe acquisition, stream resource changes, 3D LUT acquisition, bounding-box updates, phantom-pipe creation, MALL way calculation, and cursor-size policy.

The constructor integrates tightly with global DC state by setting `dc->caps`, `dc->config`, `dc->debug`, `dc->check_config`, `dc->cap_funcs`, DML1 instance state, DML2 options, optional OEM DDC service, and pipe-count-dependent DML IP parameters. It also makes pipe harvesting visible to DML by changing `dcn3_2_ip.max_num_dpp` and `dcn3_2_ip.max_num_otg`.

The DML2 setup links resource callbacks into the DML2 configuration, including firmware-based MCLK switching support, DSC release, MALL way calculation, SubVP timing margins, MALL cache geometry, and DET segment constraints.

## Risks

- Pipe-fuse handling changes both resource-pool arrays and global DML IP limits. Any mismatch between hardware instance index `i` and resource array index `j` can misprogram harvested parts.
- The destructor destroys IRQ service inside the per-pipe loop, guarded only by a null check. Because the pointer is nulled by the destroy helper, it is probably safe, but the placement makes ownership assumptions easy to miss.
- DML1/DML2 dual-path validation increases behavioral surface. Debug flags, power source selection, or stale DML2 contexts can change which bandwidth engine is used.
- SubVP phantom stream/plane creation mutates state and depends on scaling parameter rebuilds. If phantom creation partly succeeds and scaling fails, the current code only comments that cleanup/logging should happen.
- MALL sizing depends on ASIC revision and memory channel count with hardcoded SKU assumptions. Incorrect ASIC revision classification can overstate available CAB allocation.
- Free-pipe selection is designed around hardware transition limits. Changes that ignore current topology can introduce one-frame or two-frame transition delays, glitches, or unnecessary full updates.
- Register tables are mutable static objects initialized at construction time using context register offsets. Reinitialization assumptions matter if multiple contexts or unusual init ordering are introduced.

## Test and Build Signals

Build signals include clean compilation with DCN32, NBIO, DML2, and shared DCN31/DCN30/DCN20 dependencies; valid callback signatures in `dcn32_res_pool_funcs`; and successful linkage for DML2 and DCN32 FPU helpers.

Runtime construction signals include correct pipe count after `CC_DC_PIPE_DIS`, no assertions for pipe 0 or full DCN disable, successful creation of all staged resources, correct optional OEM DDC creation, and DML/DML2 options initialized with the final pipe count and MALL geometry. Validation signals include DML1 and DML2 bandwidth pass/fail consistency, correct retry when SubVP cursor support fails, stable DSC bpc mapping, correct DET allocation, and expected DRAM clock-change requirements for SubVP and firmware MCLK switching. Display transition tests should cover windowed MPO/ODM secondary-pipe selection, SubVP phantom pipe creation, MALL way calculations for multiple memory-channel counts, and post-blend 3D LUT acquire/release reuse.
