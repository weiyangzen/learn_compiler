# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn303/dcn303_resource.c

## Purpose

This file constructs and destroys the DCN 3.0.3 resource pool. It is a compact two-pipe DCN 3.0 generation resource implementation with ASIC-specific register tables, DML bounding-box setup, display capability publication, object constructors, and resource callback wiring.

Its structure closely tracks DCN302 but scales the instance counts down, uses DCN303 register and FPU headers, selects a DCN303 IRQ service and DCCG register list, and applies a more conservative pipe-split default.

## Important APIs and Data Structures

- `res_cap_dcn303` declares two timing generators, OPPs, video planes, audio blocks, stream encoders, DDCs, and DSCs, one DWB, sixteen VMIDs, and one MPC 3D LUT.
- `plane_cap` describes DCN universal planes with ARGB8888, NV12, FP16, and P010 support, 16x upscale, and 6:1-class downscale values.
- `debug_defaults_drv` enables production defaults including DCC, 8K source width, `MPC_SPLIT_AVOID`, DMUB command tables, max line-buffer use, cursor idle optimization, and DML2 disabled.
- `panel_config_defaults` leaves PSR, PSR-SU, and replay allowed.
- `res_create_funcs` supplies `read_dce_straps`, `dcn303_create_audio`, `dcn303_stream_encoder_create`, and `dcn303_hwseq_create` to common resource construction.
- `dcn303_res_pool_funcs` exports the resource operations: destroy, link encoder and panel control creation, DCN30 bandwidth validation and DML population, DCN30 watermark/DLG and writeback paths, stream add/remove, DSC attach, MCIF arbitration, 3D LUT handling, DCN303 bounding-box updates, panel defaults, startup, and tiling helpers.
- Object creation functions allocate typed DCN/DCE objects and call constructors for DIO, HUBBUB, VPG, AFMT, audio, stream encoder, clock source, HWSEQ, HUBP, DPP, OPP, timing generator, MPC, DSC, DWB, MMHUBBUB, AUX, I2C, link encoder, and panel control.

## Control Flow

`dcn303_create_resource_pool()` allocates a zeroed `struct resource_pool` and delegates setup to `dcn303_resource_construct()`. The constructor initializes BIOS register pointers, resource caps, function table, DC capabilities, MALL and cursor cache sizes, slave-plane limits, color pipeline caps, LTTPR flags, config/debug defaults, and VM helper state.

It then creates PLL clock sources and a DP DTO clock source, validates them, creates DCCG, initializes the SoC bounding box and DML instance, creates IRQ service, HUBBUB, DIO, per-pipe HUBPs and DPPs, OPPs, timing generators, DMUB PSR, ABM instances, MPC, DSCs, DWB, MMHUBBUB, AUX engines, I2C engines, generic audio/stream encoder resources, the DCN303 hardware sequencer, plane caps, ODM capacity, capability hooks, and optional OEM DDC service.

`init_soc_bounding_box()` checks the ASIC revision, copies pool pipe counts into `dcn3_03_ip`, propagates `clamp_min_dcfclk`, patches the bounding box under an FPU guard, and optionally imports BIOS SoC bounding-box details through `dcn303_fpu_init_soc_bounding_box()`.

Failures branch to `dcn303_resource_destruct()`, which releases stream encoders, child VPG/AFMT blocks, DSCs, MPC, HUBBUB, DIO, DPP/HUBP/IRQ resources, DDC/AUX/I2C objects, OPPs, timing generators, DWB/MMHUBBUB, audio, clock sources, DP clock source, 3D LUT/shaper entries, ABMs, PSR, DCCG, and OEM DDC service.

## Dependencies

Dependencies include DCN303 init/DCCG/IRQ headers, common DCN30 display objects, DCN20 DSC/resource helpers, DCE audio/AUX/I2C/clock/panel helpers, DMUB ABM and PSR, link service, VM helper, DCN303 FPU helpers, DML DCN30 helpers, generated DCN303 and DPCS register headers, and NBIO scratch-register offsets.

## Integration Points

The exported functions are `dcn303_create_resource_pool()` and `dcn303_update_bw_bounding_box()`. The resource-pool callback table integrates with common DC validation and state-building paths. DML integration is through `dcn3_03_soc` and `dcn3_03_ip`. BIOS integration includes scratch registers, LTTPR capability reads, optional SoC bounding-box info, and optional OEM I2C object creation.

## Risks

The small resource count makes array bounds especially sensitive: any change to two-pipe caps must match all register arrays, loops, and DML max values. The code logs an invalid bounding-box message with a literal `/n`, which weakens diagnostics even if behavior is unaffected. Comments for MPC 3D LUT counts appear inherited and can mislead reviewers because this variant advertises one 3D LUT. As with DCN302, IRQ destruction occurs from inside a pipe loop and depends on the destroy helper making subsequent iterations harmless.

## Test and Build Signals

Builds should catch generated register macro changes, missing DCN303 FPU helpers, resource callback type drift, and object constructor signature mismatches. Runtime validation should include two-pipe display bring-up, PSR/ABM creation, DML mode validation with DCN30 helpers, bandwidth bounding-box updates, OEM I2C paths, DSC, writeback, AUX/I2C probing, and failure injection through each constructor group.
