# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c

## Purpose

This file implements the DCN 3.1 resource pool. It expands the DCN 3.0 resource model with HPO DP stream/link encoders, APG blocks, DP 2.x-style encoder switching support, richer low-power defaults, host-VM-aware DML pipe population, and a DCN31-specific bandwidth validation wrapper.

The file owns register mappings, hardware capability publication, object construction/destruction, DML pipe patching, watermark/DLG wrappers, DET buffer policy, and the `resource_funcs` table used by display core to manage streams, planes, DSC, link encoders, writeback, and validation.

## Important APIs and Data Structures

- `struct dcn31_resource_pool` wraps `struct resource_pool base` and is downcast through `TO_DCN31_RES_POOL`.
- `res_cap_dcn31` declares four timing generators/OPPs/video planes, five audio and stream encoder resources, five DIG link encoders, four HPO DP stream encoders, two HPO DP link encoders, five PLLs/DDCs, one DWB, sixteen VMIDs, two MPC 3D LUTs, and three DSCs.
- `plane_cap` advertises universal DCN planes with ARGB8888, NV12, FP16, P010, per-pixel alpha, 16x upscale, and DCN31 downscale factors.
- `debug_defaults_drv` enables DCC, dynamic MPC split, p-state behavior, memory low-power bits, Z-state interface controls, max line-buffer use, DML host-VM override defaults, and DML2 disabled.
- `panel_config_defaults` enables PSR/replay and eDP link-rate optimization.
- HPO-specific register tables and constructors create `hpo_dp_stream_enc` with VPG/APG children and `hpo_dp_link_enc` objects.
- `dcn31_res_pool_funcs` adds DCN31-specific hooks for `link_enc_create_minimal`, link encoder assignment/unassignment through `link_enc_cfg`, `validate_bandwidth`, host-VM-aware `populate_dml_pipes`, DET buffer query, encoder-switch update, and pipe pixel-clock parameter construction.

## Control Flow

`dcn31_create_resource_pool()` allocates a `struct dcn31_resource_pool`, calls `dcn31_resource_construct()`, and returns its base on success. The constructor sets BIOS registers, resource caps, callbacks, DC caps, color caps, HPO/PCON/eDP DSC support, USB4/DPIA topology caps, LTTPR policy, debug/config defaults, and VM helper state.

Resource construction creates five PLL clock sources, with a special register-table choice for a particular B0 revision for PLL2/PLL3, then creates the DP clock source, DCCG, IRQ service, HUBBUB, DIO, per-pipe HUBPs/DPPs, OPPs, timing generators, DMUB PSR, DMUB replay, ABMs, MPC, DSCs, DWB/MMHUBBUB, AUX engines, and hardware I2C engines. It conditionally advertises four DPIA ports for selected ASIC cases, then calls common `resource_construct()` with create functions that include HPO DP stream and link encoder factories. Finally it constructs the DCN31 HW sequencer, publishes plane caps, sets ODM combine capacity, installs capability hooks, and propagates `dcn3_1_ip.max_num_dpp` into `dc->dcn_ip`.

`dcn31x_populate_dml_pipes_from_context()` starts from `dcn20_populate_dml_pipes_from_context()` and marks each DML pipe as GPUVM-backed while choosing hostVM from debug override or `dc->vm_pa_config.is_hvm_enabled`. `dcn31_populate_dml_pipes_from_context()` wraps that in an FPU section, then walks active pipe contexts to force immediate flip support, set unbounded request and DCC defaults, copy vfront porch, set DSC input BPC from timing color depth, clear DCC fractions, and choose DET buffer size based on single-plane, debug CRB policy, stream count, and upscaling.

`dcn31_validate_bandwidth()` allocates DML pipe params, calls `dcn30_internal_validate_bw()` under the FPU guard, optionally forces programming mode when no pipes exist, calculates watermarks/DLG only for programming validation, logs DML failure status on error, and returns `DC_OK` or `DC_FAIL_BANDWIDTH_VALIDATE`.

`dcn31_update_dc_state_for_encoder_switch()` updates pixel-rate dividers, rebuilds pipe pixel-clock params, and rebuilds audio outputs for DP1/DP2 encoder switching when FPU support is compiled in; otherwise it logs and asserts.

Destruction releases classic stream encoders, HPO stream/link encoders, DSCs, MPC, HUBBUB, DIO, pipe objects, DDC/AUX/I2C objects, OPPs, timing generators, writeback objects, audio, clock sources, 3D LUTs, DP clock source, ABMs, PSR, replay, and DCCG.

## Dependencies

Dependencies include DCN31 init, HUBBUB, HUBP, OPTC, DCCG, panel control, HPO DP stream/link encoder, APG, VPG/AFMT, and link encoder headers; common DCN20/DCN30 resource/DML helpers; DCE clock/audio/HWSEQ/AUX/I2C and DMUB ABM/PSR/replay helpers; generated DCN/DPCS/MMHUB/NBIO register headers; VM helper; and `link_enc_cfg` for link encoder assignment.

## Integration Points

The exported APIs are `dcn31_create_resource_pool()`, `dcn31_validate_bandwidth()`, `dcn31_calculate_wm_and_dlg()`, `dcn31_populate_dml_pipes_from_context()`, `dcn31_populate_dml_writeback_from_context()`, `dcn31_set_mcif_arb_params()`, `dcn31_get_det_buffer_size()`, and `dcn31_update_dc_state_for_encoder_switch()`. The callback table integrates these with generic DC validation, state construction, stream management, link management, and display programming.

## Risks

This file has many resource counts that must stay aligned across `res_cap_dcn31`, register arrays, HPO creation, link encoder config, and DML IP limits. HPO encoder lifecycle adds nested child resources, so destructor omissions can leak or double free. `dcn31_validate_bandwidth()` depends on the shape of DML validation status arrays for failure logging. Encoder switching depends on FPU-enabled builds; non-FPU configurations intentionally assert for functionality that cannot be compiled there. DET buffer policy is partly debug-controlled and can alter validation outcomes for single-stream, upscaled, or multi-stream cases.

## Test and Build Signals

Build coverage should include FPU and non-FPU configurations, generated register headers, HPO constructors, link encoder config symbols, and callback signature compatibility. Runtime tests should cover classic DP/HDMI, HPO DP, DPIA/USB4 link enumeration, DP1-to-DP2 encoder switching with audio, PSR and replay creation, DML validation success/failure paths, hostVM override modes, DET buffer policy branches, DSC, writeback, 3D LUTs, and allocation-failure cleanup.
