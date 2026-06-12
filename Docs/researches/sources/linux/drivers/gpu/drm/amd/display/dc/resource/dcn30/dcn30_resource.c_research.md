# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn30/dcn30_resource.c

## Purpose

This file implements the DCN 3.0 resource pool for Sienna Cichlid/Navi2x-class display hardware. It defines DCN3 register tables and factories, resource construction/destruction, DML bandwidth validation with 2-way and 4-way ODM/MPC split support, writeback arbitration, MPC 3D LUT allocation, firmware-assisted MCLK-switch support, and dynamic bandwidth bounding-box updates.

## Important APIs/Data Structures

- `dcn30_create_resource_pool()` is the exported constructor for `struct dcn30_resource_pool`.
- `dcn30_res_pool_funcs` installs DCN3 callbacks for validation, watermark/DLG calculation, SOC watermark update, DML pipe/writeback population, stream add, MCIF arbitration, 3D LUT acquire/release, bandwidth bounding-box update, panel defaults, and reused DCN20 helpers.
- `res_cap_dcn3`, `plane_cap`, `debug_defaults_drv`, `config_defaults`, and `panel_config_defaults` define DCN3 resource limits and policies.
- DCN3 register tables cover clock sources, ABM, audio, VPG, AFMT, stream encoders, AUX/HPD/link encoders, panel control, DPP, OPP, DWB, MMHUBBUB, DSC, MPC, OTG, HUBP, HUBBUB, DCCG, HWSEQ, and VMID.
- `dcn30_internal_validate_bw()` is the central validation engine, handling DML voltage selection, self-refresh preference, split/merge topology mutation, DSC validation, and DML repopulation.
- `dcn30_acquire_post_bldn_3dlut()` and `dcn30_release_post_bldn_3dlut()` manage MPC post-blend 3D LUT and shaper resources.
- Firmware-assisted MCLK switching is handled by `dcn30_can_support_mclk_switch_using_fw_based_vblank_stretch()` and `dcn30_setup_mclk_switch_using_fw_based_vblank_stretch()`.

## Control Flow

- Construction reads pipe fuses and accepts either all pipes or a single-pipe fuse recipe; unexpected fuse patterns are logged and forced to single pipe.
- `dcn30_resource_construct()` sets DC caps including larger scaling ratio, MALL/cache values, DCN3 color features, LTTPR BIOS caps, DMCUB support, max vtotal policy, VM helper state, clock sources, DCCG, SOC bounding boxes, DML instance, IRQ service, HUBBUB, DIO, HUBP/DPP/OPP/TG resources, DMUB PSR, per-pipe ABM, MPC with 3D LUT count, DSCs, DWB/MMHUBBUB, AUX/I2C engines, shared stream/audio resources, hardware sequencer, plane caps, and optional OEM I2C.
- DML pipe population wraps DCN20 population and then forces DCN3 line-buffer depth to `dm_lb_16`.
- `dcn30_validate_bandwidth()` allocates DML pipes, calls `dcn30_internal_validate_bw()` inside the FPU guard, and, for programming validation, calculates watermarks and DLG after validation succeeds.
- `dcn30_internal_validate_bw()` merges stale splits, updates SOC for watermark A, populates DML pipes, chooses a voltage level with self-refresh/MCLK-switch policy, applies DCN20 split flags, enforces MPO/ODM constraints, executes requested merges and 2-way/4-way splits, rebuilds scaling parameters, validates DSCs, and repopulates DML pipes if topology changed.
- `dcn30_update_bw_bounding_box()` converts clock table entries into DCN3 SOC states by combining DCFCLK station targets with optimal UCLK-derived DCFCLK values, then calls FPU helpers to patch the bounding box.

## Dependencies

- DCN20 shared helpers for DSC allocation/validation, pipe merge flags, stream remove, secondary DPP pipe acquisition, DCC cap query, unknown-plane patching, DWB concepts, and DML base population.
- DCN30 hardware block headers for DPP, HUBBUB, MPC, HUBP, OPP, VPG, AFMT, stream/link encoders, DCCG, DWB, MMHUBBUB, and related register offset/mask headers.
- DML/FPU helpers from `dml/dcn30/dcn30_fpu.h` and `display_mode_vba_30.h`.
- BIOS and firmware data for LTTPR, VRAM channel count, OEM I2C, and ASIC revision validation.
- DMUB services for PSR and ABM, plus DC trace/log helpers for bandwidth validation tracing.

## Integration Points

- Higher-level ASIC initialization selects `dcn30_create_resource_pool()`.
- Generic resource management enters through `dcn30_res_pool_funcs`; many DCN3-specific features are exposed only through this callback table.
- DML integrates through `dml_init_instance()`, pipe population, voltage validation, watermark/DLG calculation, SOC update, and bandwidth bounding-box update.
- Link/display IO integration uses DCN3 link encoders, stream encoders, VPG/AFMT blocks, AUX/I2C engines, DIO, audio, and virtual encoders from shared `resource_construct()`.
- Color management integrates through MPC 3D LUT/shaper pools and cap fields advertising post-blend color processing.
- Firmware power features integrate through DMUB MCLK-switch caps, FAMS debug flags, FreeSync/VRR stream state, and watermark setup.

## Risks

- DCN3 validation mutates pipe topology more aggressively than DCN20, including 4-way splits and explicit merge handling. Incorrect old-index reuse can shift pipe assignments and cause transient underflow or programming mismatches.
- Pipe-fuse handling only accepts two recipes; future fuse layouts need updates or they will be forced to single-pipe operation.
- Bounding-box updates depend on clock table ordering and nonzero memory clocks. Bad SMU/BIOS clock data can produce invalid DML states.
- 3D LUT acquisition writes RMU mux state into shared LUT objects. Missing release can leave stale mux ownership and block later color programming.
- Firmware-assisted MCLK switch requires a narrow set of stream, VRR, FreeSync, DMUB, and refresh-rate conditions. Relaxing checks can break p-state or panel timing behavior.
- Many functions call FPU helpers and must stay inside `DC_FP_START()`/`DC_FP_END()` regions.
- Construction wraps a large block in an FPU guard and has many failure labels; any new resource must be paired with destruction and must preserve `DC_FP_END()` on all exits.

## Test/Build Signals

- Build signal: DCN3 register macros, DML/FPU helpers, DMUB objects, and reused DCN20 APIs must compile together.
- Initialization signal: all-pipe and single-pipe fuse configurations should produce coherent pool counts, DML IP counts, and populated resource arrays.
- Validation signal: modes covering DSC, 2-way/4-way ODM, 2-way/4-way MPC, writeback, MPO with and without windowed ODM, and programming vs non-programming validation should exercise `dcn30_validate_bandwidth()`.
- Color signal: acquiring and releasing all MPC 3D LUTs should update `is_mpc_3dlut_acquired` and clear LUT state on release.
- Power signal: FAMS/MCLK-switch checks should be tested with single-display high-refresh FreeSync, VRR gaming-disable debug policy, disabled DMUB cap, and panel patch disablement.
- Cleanup signal: constructor failure injection should release PSR, multiple ABMs, DWB/MMHUBBUB, DSCs, encoders, and shared resources without missing `DC_FP_END()`.
