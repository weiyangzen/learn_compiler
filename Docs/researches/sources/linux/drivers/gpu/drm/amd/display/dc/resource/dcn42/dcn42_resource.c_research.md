# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c

## Purpose
This file is the DCN 4.2 resource-pool implementation for AMD Display Core. It defines DCN42 register tables, capability defaults, factory functions, resource destruction, bandwidth validation hooks, pixel clock setup, and the top-level `dcn42_create_resource_pool()` entry used to instantiate all display hardware objects for this ASIC generation.

## Important APIs/Data Structures
- `dcn42_create_resource_pool()` allocates `struct dcn42_resource_pool`, constructs it, and returns the embedded `struct resource_pool`.
- `dcn42_resource_construct()` initializes register tables, ASIC/DC caps, debug defaults, DML2 options, and hardware resource objects.
- `dcn42_res_pool_funcs` publishes resource callbacks such as `validate_bandwidth`, link encoder creation, pipe acquire/release, DML2 bounding-box update, MCACHE programming, and pixel clock parameter construction.
- `res_cap_dcn42`, `plane_cap`, `debug_defaults_drv`, and `config_defaults` encode static DCN42 capability and policy defaults.
- Static register arrays and masks/shifts cover clock sources, ABM, audio, VPG/APG, stream encoders, HPO DP, DPP, OPP, DSC, MPC, OPTC, HUBP/HUBBUB, DCCG, PG_CNTL, HWSEQ, VMID, AUX, I2C, DWB, and MMHUBBUB.

## Control Flow
Construction starts by initializing BIOS, clock source, ABM, and DCCG register structures, then binds BIOS scratch registers through `ctx->dc_bios->regs`. It reads pipe fuses, reduces pipe count for harvested pipes, installs `dcn42_res_pool_funcs`, and populates numerous `dc->caps`, `dc->config`, and `dc->debug` fields. It then creates clock sources, DCCG, power-gate control, IRQ service, HUBBUB, per-pipe HUBP/DPP/OPP/TG/ABM resources, PSR and Replay objects, MPC, DSC, DWB, MMHUBBUB, AUX/I2C engines, common audio/stream/HWSEQ resources through `resource_construct()`, and DML2 callbacks/options. Any creation failure jumps to `create_fail`, destructs partially built resources, and returns false.

Runtime callbacks are narrower. `dcn42_validate_bandwidth()` wraps DML2 validation in `DC_FP_START/END` and, for programming validation, calls `dcn42_decide_zstate_support()`. `dcn42_update_bw_bounding_box()` reinitializes DML2 state under FPU protection. `dcn42_prepare_mcache_programming()` delegates to DML2 MCACHE programming when DML 2.1 is enabled. `dcn42_build_pipe_pix_clk_params()` derives requested pixel clocks, TMDS/DP pixels-per-cycle, color depth, controller ID, and PLL dividers from the pipe and stream state.

## Dependencies
This file depends on a broad slice of DC hardware blocks and shared resource helpers: DCN32/DCN401/DCN35/DCN20 resources, DML2 wrapper APIs, link encoder configuration, DMUB ABM/PSR/Replay, AUX/I2C engines, IRQ service, BIOS register helpers, VMID helpers, clock source and DCCG implementations, HUBP/HUBBUB/DPP/MPC/OPP/OPTC/DSC/DWB/MMHUBBUB constructors, and DC fixed policy/config structures. It also depends on the DCN42-specific FPU policy in `dcn42_resource_fpu.c`.

## Integration Points
The exported `dcn42_create_resource_pool()` is selected by the wider display driver for DCN 4.2 hardware. The constructed `resource_pool` provides factories and behavior through `dcn42_res_pool_funcs`; common code later invokes these callbacks for link encoder assignment, bandwidth validation, stream resource management, DSC acquisition, DML2 updates, and MCACHE programming. The file also enables SPL integration by setting `dc->config.use_spl`, `dc->config.prefer_easf`, sharpness ranges, and `dc->caps.scl_caps.sharpener_support`.

## Risks
The file is register- and instance-count heavy; mismatches between register arrays, fuse handling, and `res_cap_dcn42` can create out-of-bounds or missing-resource failures. Partial allocation paths rely on `dcn42_resource_destruct()` to match every constructor, so new resources require symmetric cleanup. Several policy defaults directly affect power management, DML2 validation, ODM, cursor size, sharpness, and AUX/link behavior. The allocation in `dcn42_create_resource_pool()` uses `sizeof(struct dcn401_resource_pool)` for a `struct dcn42_resource_pool *`, which should be checked against struct layout expectations.

## Test/Build Signals
This file must compile with the DCN42 resource headers and all referenced block constructors. Useful build signals are successful AMD display driver compilation, no unresolved DCN42/DCN401 symbols, and no struct-size or register macro errors. Runtime validation signals include successful resource pool creation on DCN42 hardware, DML2 bandwidth validation passing expected modes, display bring-up across DP/HDMI/eDP/DPIA paths, SPL sharpener capability present, and clean teardown after injected allocation failures.
