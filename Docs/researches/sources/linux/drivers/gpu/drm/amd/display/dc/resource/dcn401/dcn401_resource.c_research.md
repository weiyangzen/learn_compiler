# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c

## Purpose

This file implements resource-pool creation and key resource callbacks for DCN 4.01 hardware. Compared with the DCN35-derived files, it wires DCN401-specific HUBBUB, MPC, HUBP, DPP, OPTC, DSC, DCCG, stream/link encoders, MALL/MCache behavior, pipe-fuse handling, DML2.1 options, cursor/SubVP validation behavior, and default GFX address tiling. The public entry point is `dcn401_create_resource_pool()`.

## Important APIs and Data Structures

`res_cap_dcn4_01` declares a four-pipe design with four timing generators, OPPs, video planes, audio blocks, stream encoders, HPO stream encoders, HPO link encoders, PLLs, DDC paths, MPC 3D LUTs, DSCs, 16 VMIDs, and one DWB. `plane_cap` describes universal planes with ARGB8888, NV12, FP16, and P010 support, 6:1 downscale limits, and 64-pixel alignment-style trailing fields. `debug_defaults_drv` enables DML2 and DML2.1, FAMS 2.1 settings, cursor-related behavior, MCache/MALL-related tuning, scaler/sharpener preferences, and DCN4 power behavior.

The file exposes several non-static APIs declared in the header: `dcn401_patch_unknown_plane_state()`, `dcn401_validate_bandwidth()`, `dcn401_prepare_mcache_programming()`, `dcn401_get_default_tiling_info()`, `dcn401_get_vstartup_for_pipe()`, and `dcn401_get_power_profile()`. The main callback table, `dcn401_res_pool_funcs`, routes generic Display Core resource operations to DCN401-specific or DCN32/DCN30 helper implementations.

Static register arrays and shift/mask tables cover BIOS, clock sources, ABM, audio, VPG, AFMT, APG, stream/link/HPO encoders, DPP, OPP, AUX/I2C, DWB, MMHUBBUB, DSC, MPC, OPTC, HUBP, HUBBUB, DCCG, HWSEQ, VMID, and DIO. DCN401 uses DCN401-specific constructors for major display-pipe blocks such as HUBBUB, HUBP, DPP, MPC, DSC, DCCG, OPTC, and stream/link encoders.

## Control Flow

`dcn401_resource_construct()` initializes register tables, reads pipe fuses through `read_pipe_fuses()`, computes the number of usable pipes, asserts if pipe 0 or the full DCN is disabled, and then sets the resource callback table. It populates caps for cursor size/cache, MALL/CAB allocation, SubVP timing margins, color pipeline, HPO DP, PCON, DSC, AUX timeout, DMCUB, LTTPR, SPL/sharpener, and DCN4-specific config flags. It creates four pixel clock sources plus the DP DTO source, DCCG, IRQ service, HUBBUB, DIO, and then loops over physical pipe instances while skipping fused-off pipes. For each live pipe it creates HUBP, DPP, OPP, timing generator, and ABM entries in compact resource-pool arrays.

The constructor then creates PSR, MPC, DSCs, DWB, MMHUBBUB, AUX and I2C engines, and delegates common audio/HWSEQ/stream/HPO/virtual encoder creation to `resource_construct()`. It initializes DCN401 hardware sequencer functions, installs plane caps and cap callbacks, optionally creates an OEM DDC service from BIOS firmware info, applies a default SDPIF request limit, and configures DML2/DML2.1 options including native SoC bounding-box construction, pipe mapping callbacks, forced TDLUT, SubVP callbacks, MALL configuration, DET segment sizing, and a separate DC-power DML2 option copy. Constructor failure jumps to `dcn401_resource_destruct()`.

`dcn401_resource_destruct()` releases stream encoder children, HPO encoders, DCN401 DSC objects, MPC, HUBBUB, pipe resources, IRQ service, DDC engines, OPPs, timing generators, DWB/MMHUBBUB, audio, clock sources, LUT/shaper resources, DP clock source, ABM, PSR, DCCG, DIO, and the optional OEM DDC service.

`dcn401_validate_bandwidth()` first clears stale cursor/SubVP limitations where allowed, runs `dml2_validate()` when DML2 is enabled, then checks if SubVP plus cursor attributes are still supported during programming validation. If a hardware cursor is incompatible with SubVP, it marks the stream cursor SubVP limit, returns `DC_FAIL_HW_CURSOR_SUPPORT`, and retries validation with SubVP disabled by that limit. `dcn401_prepare_mcache_programming()` calls `dml2_prepare_mcache_programming()` under FPU guard when DML2.1 is active.

`dcn401_build_pipe_pix_clk_params()` derives pixel-clock parameters from stream timing, DSC padding, link encoder assignment, TMDS/DP signal type, YCbCr420/422 handling, 3D frame packing, clock dividers, and DP stream-encoder pixels-per-cycle. `dcn401_update_bw_bounding_box()` recalculates MALL/CAB allocation from memory-channel count and reinitializes active DML2 contexts. `dcn401_get_power_profile()` maps current dramclk to a memory DPM level.

## Dependencies

The file depends on Display Core resource infrastructure, DC state helpers, DML2 wrapper code, DCN401 block implementations, DCN32/DCN321 and DCN30 helper functions, generated DCN 4.1.0 and NBIF 6.3.1 register headers, DMUB ABM/PSR, VM helper, link service, link encoder configuration, and generic DCE audio/AUX/I2C/clock-source code. ASIC revision macros influence MALL channel clamping and DCC plane width limits.

## Integration Points

The resource factory integrates DCN401 with the ASIC family initialization path. `dcn401_res_pool_funcs` is consumed throughout mode validation, pipe allocation, stream management, SubVP/MALL programming, writeback, DSC allocation, link encoder selection, pixel clock programming, and tiling defaults. Optional OEM I2C/DDD service creation integrates BIOS firmware information with link services. DML2/DML2.1 callbacks integrate validation, MCache programming, SubVP p-state handling, and MALL way calculation.

## Risks

Pipe-fuse handling compacts live physical pipe instances into pool arrays; any consumer that assumes array index equals physical instance can misprogram harvested parts. MALL/CAB sizing depends on memory-channel counts and ASIC revision clamps. Cursor/SubVP retry logic mutates DC state limits during validation, so stale limits or missing clear paths can affect later validations. The constructor has many policy defaults for SPL, sharpness, FAMS, DML2.1, SubVP margins, and request limits, all of which can affect power and mode support. Like the other resource files, manual cleanup requires every new allocation to be mirrored in the destructor.

## Test and Build Signals

Build signals include successful expansion of DCN401 register-list macros, all DCN401 block constructor signatures matching, and exported helper declarations matching the header. Runtime smoke tests should confirm resource creation on GC 12.0.0 and GC 12.0.1 style revisions, pipe-fuse scenarios, MALL sizing, AUX/I2C link discovery, HPO DP paths, DSC, DWB, PSR, and OEM DDC creation when BIOS advertises it. Validation tests should cover DML2 and DML2.1, SubVP with and without cursor support, MCache preparation, DC-power validation options, pixel-clock parameter generation for DP/TMDS/YUV420/DSC, and clean teardown.
