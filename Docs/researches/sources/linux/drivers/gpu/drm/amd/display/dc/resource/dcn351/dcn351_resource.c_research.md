# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c

## Purpose

This file implements DCN 3.5.1 resource-pool construction for AMDGPU Display Core. It translates the DCN351 register layout and ASIC capability assumptions into a populated `struct resource_pool` containing clock sources, IRQ service, HUBBUB, DIO, HUBPs, DPPs, OPPs, timing generators, stream encoders, HPO encoders, DSCs, DWB/MMHUBBUB, AUX/I2C engines, ABM, PSR, Replay, DCCG, and power-gating control. The public entry point is `dcn351_create_resource_pool()`, which allocates a `struct dcn351_resource_pool`, calls `dcn351_resource_construct()`, and returns the embedded base pool.

## Important APIs and Data Structures

The central data structure is `struct dcn351_resource_pool`, whose only field is `struct resource_pool base`. Static register arrays and shift/mask tables describe DCN351 hardware blocks: BIOS scratch registers, clock sources, ABM, audio, VPG, AFMT, APG, stream encoders, AUX/I2C, link encoders, HPO DP encoders, DPP, OPP, DWB, MMHUBBUB, DSC, MPC, OPTC, HUBP, HUBBUB, DCCG, PG control, HWSEQ, VMID, and DIO.

`res_cap_dcn351` declares four timing generators, OPPs, video planes, DSCs, HPO stream encoders, 16 VMIDs, five DDC paths, five stream encoders, two HPO link encoders, one DWB, and two MPC 3D LUTs. `plane_cap` describes universal planes with ARGB8888, NV12, FP16, and P010 support, large upscale limits, and 6:1 downscale constraints for YUV/FP16. `debug_defaults_drv`, `config_defaults`, and `panel_config_defaults` seed runtime behavior for production drivers, including DML2 use, power features, low-power settings, eDP/PSR/Replay defaults, ODM policy, and DisplayPort policies.

The main callback tables are `res_create_funcs` and `dcn351_res_pool_funcs`. `res_create_funcs` supplies shared `resource_construct()` with constructors for audio, stream encoders, HPO DP stream/link encoders, HWSEQ, and strap reading. `dcn351_res_pool_funcs` exposes lifecycle and resource operations: destroy, link encoder creation/assignment, panel control creation, bandwidth validation, DML pipe population, stream add/remove, DSC attach, writeback population, MCIF arbitration, 3D LUT allocation, bandwidth bounding-box updates, unknown-plane patching through DCN35, panel config defaults, DPIA preferred engine lookup, DET buffer size, pipe startup timing, encoder-switch state update, pixel clock parameter build, and default tiling info.

## Control Flow

`dcn351_resource_construct()` initializes register tables first, assigns BIOS register pointers, installs `res_cap_dcn351` and `dcn351_res_pool_funcs`, then programs high-level `dc->caps`, `dc->config`, `dc->debug`, color capabilities, host-router/DPIA counts, ASSR/LTTPR behavior, VM helper state, and DML-related defaults. It creates five pixel clock sources plus a DP DTO clock source, initializes the legacy DML instance as a temporary compatibility path, creates DCCG and PG control, then installs the DCN351 IRQ service.

After global blocks are present, the constructor creates HUBBUB and DIO, then loops over four pipes creating HUBPs and DPPs. Separate loops create OPPs, timing generators, ABMs, DSCs, DWB, MMHUBBUB, AUX engines, and I2C hardware. It configures USB4/DPIA count, delegates shared audio/stream/HPO/virtual encoder creation to `resource_construct()`, constructs the DCN351 hardware sequencer, installs plane caps, and configures DML2 options and callbacks. Every failed allocation or constructor jumps to `create_fail`, which calls `dcn351_resource_destruct()`.

`dcn351_resource_destruct()` is the inverse cleanup path. It releases stream encoders and child VPG/AFMT objects, HPO stream/link encoders, DSCs, MPC, HUBBUB, DPPs, IPPs, HUBPs, IRQ service, AUX/I2C engines, OPPs, timing generators, DWB/MMHUBBUB, audio, clock sources, MPC LUT/shaper transfer functions, DP clock source, ABM, PSR, Replay, PG control, DCCG, and DIO.

Bandwidth control enters through `dcn351_validate_bandwidth()`. It calls `dml2_validate()` inside the `DC_FP_START()`/`DC_FP_END()` FPU guard, selecting the DC-power DML2 context when the state power source is DC. For programming validation it then calls `dcn35_decide_zstate_support()`. `populate_dml_pipes_from_context_fpu()` and `dcn351_update_bw_bounding_box()` are similar FPU-guarded wrappers around DCN351 FPU helpers.

## Dependencies

This file depends on shared Display Core resource infrastructure (`resource.h`, `core_types.h`, `dc.h`), DCN 2.x/3.x resource helpers, DCN35 block implementations, DCN351-specific init and IRQ service, DML/DML2 wrappers, DMUB ABM/PSR/Replay helpers, VM helper, link encoder configuration, and generated DCN 3.5.1 register offset and mask headers. It also uses kernel allocation/free helpers, debug macros, and DC floating-point guard macros.

## Integration Points

The primary integration point is the DC family initialization path that selects `dcn351_create_resource_pool()` for a DCN351 ASIC. The resulting `resource_pool` callbacks are consumed by higher-level mode validation, pipe allocation, stream construction, link encoder assignment, writeback setup, and hardware sequencing. `resource_construct()` integrates common audio/stream/HPO/virtual encoder setup. `dcn351_hw_sequencer_construct()` plugs DCN351-specific sequencer functions into `dc`. DML2 options are initialized here and later used by validation and programming flows.

## Risks

The file is heavy on hand-maintained register tables and fixed array sizes, so register-list drift or mismatched `res_cap` counts can cause out-of-bounds access or missing hardware programming. Failure cleanup is broad but manual; constructor changes need matching destructor updates. `dcn351_resource_destruct()` destroys `pool->base.irqs` inside the pipe loop, which is safe after the first destroy only if the destroy helper nulls the pointer as expected. Several comments mark temporary DML1/DML2 compatibility and TODO areas, making bandwidth behavior sensitive to external DML changes. The constructor hardcodes low-power, ODM, DPIA, and request-limit policies that can regress platform-specific behavior.

## Test and Build Signals

Useful build signals are successful compilation of the AMDGPU DCN351 resource object and generated-register macro expansion. Runtime smoke signals include successful display-core initialization on DCN351 hardware, no `DC: failed to create ...` errors during resource pool creation, valid DML2 mode validation, working AUX/I2C link discovery, PSR/Replay creation, HPO DP path creation, and clean teardown without leaks or double-free reports. Bandwidth-sensitive tests should exercise AC/DC DML2 contexts, ODM transitions, DSC, writeback, USB4/DPIA links, and z-state decisions.
