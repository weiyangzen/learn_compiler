# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c

## Purpose

This file constructs and exports the AMD Display Core resource pool for DCN 3.1.6 hardware. It is a DCN31-family resource glue layer: it binds DCN316 register definitions to shared DCN30/DCN31 hardware block constructors, sets display and color capabilities on `struct dc`, installs resource callbacks, and provides DCN316-specific DML pipe population and bandwidth bounding-box hooks.

The file is structurally close to the DCN315 implementation, but uses DCN316 register headers, DPCS 4.2.3 definitions, a DCN31 IRQ service, DCN316 DIO and stream encoder constructors, and a simpler DET allocation policy.

## Important APIs and Data Structures

- `dcn316_create_resource_pool(const struct dc_init_data *init_data, struct dc *dc)` allocates `struct dcn316_resource_pool`, constructs it, and returns the embedded `struct resource_pool`.
- `dcn316_resource_construct()` is the central initializer for capabilities, debug policy, register-backed hardware objects, DML integration, and resource callback wiring.
- `dcn316_resource_destruct()` and `dcn316_destroy_resource_pool()` tear down all resource arrays, common resource objects, clock sources, ABM/PSR objects, DCCG, DIO, and the wrapper allocation.
- `dcn316_populate_dml_pipes_from_context()` delegates common DCN31x DML pipe setup, then applies DCN316 immediate-flip, DCC, DSC bpc, DET sizing, and unbounded-request policy.
- `dcn316_update_bw_bounding_box()` wraps `dcn316_update_bw_bounding_box_fpu()` with the DC FPU guard macros.
- `dcn316_res_pool_funcs` is the callback table exported through `pool->base.funcs`.
- `res_cap_dcn31` declares the hardware topology as four timing generators, OPPs, and video planes; five audio, stream encoder, link encoder, DDC, and PLL resources; four HPO DP stream encoders; two HPO DP link encoders; one DWB; sixteen VMIDs; two MPC 3D LUTs; and three DSC instances.
- Static defaults include `plane_cap`, `debug_defaults_drv`, `config_defaults`, and `panel_config_defaults`.

## Control Flow

`dcn316_resource_construct()` sets BIOS register access, attaches `res_cap_dcn31` and `dcn316_res_pool_funcs`, initializes pipe and MPCC counts, and fills public `dc->caps`. It enables 4-to-1 MPC, configures display, link, color, and APU flags, reads VBIOS LTTPR support when the BIOS callback exists, applies check and debug defaults, and initializes VM helper state for sixteen VMIDs.

The constructor then builds hardware objects in a fixed sequence: PLL and DP clock sources, DCCG, IRQ service, HUBBUB, DIO, per-pipe HUBP and DPP, OPP, timing generator, PSR, ABM, MPC, DSC, DWB, MMHUBBUB, AUX, I2C, then common resources through `resource_construct()` with `res_create_funcs`. After common construction it initializes the DCN31 hardware sequencer, copies `plane_cap` into each plane slot, sets the maximum ODM combine factor, installs cap functions, and copies `dcn3_16_ip.max_num_dpp` into `dc->dcn_ip->max_num_dpp`.

Any failed allocation or constructor call jumps to `create_fail`, calls `dcn316_resource_destruct()`, and returns false to the public factory.

The DML pipe path calls `dcn31x_populate_dml_pipes_from_context()` inside FPU guards, then walks active pipes. For each active pipe it forces immediate flip support, disables unbounded requests by default, copies vertical front porch, sets `dcc_rate` to 3, zeros DCC fractions, and maps DSC-enabled timing color depth to 8/10/12 bpc. It computes a common DET buffer size from usable return buffer space divided by pipe count, rounded down to 64 KB segments, capped at 384 KB, and asserted to be at least the DCN316 default DET size. For a single active pipe, small dual-plane formats reduce DET to one quarter of usable space, while non-dual-plane formats force a 192 KB DET size and enable unbounded request mode.

## Dependencies

The file includes DC service and resource headers, DCN20/DCN30/DCN31 shared hardware block headers, DCN316 resource header, DCN316 register offset/mask headers, DPCS 4.2.3 headers, DCE clock/audio/AUX/I2C/HWSEQ headers, DMUB ABM and PSR headers, DML display-mode headers, VM helper, VMID, and link encoder configuration.

External functions are mainly common-generation constructors and helpers: DCN31 DCCG/HUBBUB/HUBP/DPP/OPP/OPTC/HPO/panel/HWSEQ creation, DCN30 DWB and MMHUBBUB support, DCN20 DSC and resource helpers, DCE AUX/I2C/audio/clock helpers, `resource_construct()`, `dcn31x_populate_dml_pipes_from_context()`, `dcn31_validate_bandwidth()`, `dcn31_calculate_wm_and_dlg()`, `dcn316_update_bw_bounding_box_fpu()`, and `dcn31_update_soc_for_wm_a()`.

## Integration Points

`dcn316_create_resource_pool()` is the public entry point for DCN316 resource setup. The returned `struct resource_pool` integrates through `dcn316_res_pool_funcs`, whose callbacks delegate much of the behavior to shared DCN20/DCN30/DCN31 helpers while retaining DCN316-specific DML population and bandwidth bounding-box update behavior.

`res_create_funcs` integrates with common `resource_construct()` by providing callbacks for DCE straps, audio, DCN316 stream encoders, DCN31 HPO DP stream/link encoders, and DCN31 HW sequencer creation.

The constructor mutates global display-core state through `struct dc`: caps, color capability bits, debug options, VBIOS LTTPR flags, DML IP limits, max plane count, plane capabilities, and cap function pointers.

## Risks

- The file has many static register tables generated through macros. Register header changes, instance-count drift, or using the wrong DPCS generation can break hardware programming.
- Construction and destruction ownership must remain synchronized with `resource_construct()`. Failure paths run partial teardown, so missing nulling or mismatched destroy functions are high-risk.
- The DET sizing policy is simpler than DCN315 but still affects DML validation, unbounded request mode, p-state behavior, and single-pipe performance.
- The HDCP I2C speed is set to 5 kHz as a workaround while normal I2C is 100 kHz; changes to this value can alter link authentication behavior.
- FPU-only bandwidth helpers must remain inside `DC_FP_START()`/`DC_FP_END()` blocks.

## Test and Build Signals

Build signals include successful compilation with DCN316 and DPCS 4.2.3 register headers, valid function-pointer assignments in `dcn316_res_pool_funcs`, and link-time availability of `dcn3_16_ip` and `dcn316_update_bw_bounding_box_fpu()`.

Runtime signals include successful construction without `dm_error()` messages, creation of all clock, DCCG, IRQ, HUBBUB, DIO, pipe, DSC, writeback, AUX/I2C, and common resources, stable DML validation across DSC and immediate-flip cases, and correct single-pipe DET/unbounded-request behavior. Partial-construction failure injection would validate that `dcn316_resource_destruct()` safely handles null and partially initialized entries.
