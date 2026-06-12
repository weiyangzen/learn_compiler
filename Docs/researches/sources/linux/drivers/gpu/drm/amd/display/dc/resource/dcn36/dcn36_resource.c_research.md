# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn36/dcn36_resource.c

## Purpose

This file implements resource-pool creation for DCN 3.6 display hardware. It is structurally close to the DCN 3.5 family implementation but uses DCN36 register offsets, IRQ service, HWSEQ setup, debug defaults, and resource callbacks. Its public entry point is `dcn36_create_resource_pool()`, which allocates `struct dcn36_resource_pool`, constructs all hardware block abstractions, and returns the generic `struct resource_pool`.

## Important APIs and Data Structures

`res_cap_dcn36` describes the available hardware: four timing generators, OPPs, video planes, DSCs, HPO stream encoders, 16 VMIDs, five DDC paths, five stream encoders, two HPO link encoders, one DWB, and two MPC 3D LUTs. Static register arrays and shift/mask structures cover the same block families as DCN35-derived parts: clock sources, ABM, audio, VPG, AFMT, APG, link/stream/HPO encoders, DPP, OPP, DWB, MMHUBBUB, DSC, MPC, OPTC, HUBP, HUBBUB, DCCG, PG control, HWSEQ, VMID, DIO, AUX, and I2C.

`debug_defaults_drv` enables DML2, eDP 1.5 support, IPS/z-state related delays, memory low-power defaults, root clock optimizations, double-buffered DSC power-gating support, and DCN36-specific timeout behavior. `dcn36_res_pool_funcs` supplies the resource operation table used by generic Display Core code. Notable callbacks include DCN35 link encoder creation, DCN31 minimal link encoder creation, DCN35 bandwidth validation, DCN35 bandwidth bounding-box updates, DCN20 unknown-plane patching, DCN36 DPIA preferred engine lookup, and DCN10 tiling defaults.

## Control Flow

`dcn36_resource_construct()` initializes register tables, assigns BIOS register descriptors, installs `res_cap_dcn36` and `dcn36_res_pool_funcs`, and fills `dc->caps`, `dc->config`, `dc->debug`, and color capabilities. It enables DCN-style display features such as HPO DP, HDMI 2.1 PCON support, eDP DSC, extended AUX timeout, DMCUB, seamless ODM, z-state, IPS, LTTPR awareness, and pipe-context sync logic. It sets sequential ONO only for internal hardware revisions at or above `0x40` and disables HBR audio for DP2 through `dc->config.disable_hbr_audio_dp2`.

The creation phase builds five clock sources plus the DP DTO source, initializes a compatibility DML instance, creates DCCG, PG control, the DCN36 IRQ service, HUBBUB, DIO, four HUBP/DPP pairs, OPPs, timing generators, PSR, Replay, ABMs, MPC, DSCs, DWB/MMHUBBUB, AUX engines, and hardware I2C engines. It sets the USB4 DPIA count to four unless debug disables DPIA, delegates common audio/stream/HPO/virtual creation to `resource_construct()`, calls `dcn35_hw_sequencer_construct()`, installs plane caps, and configures DML2 callback options. On any creation failure it jumps to cleanup through `dcn36_resource_destruct()`.

`dcn36_resource_destruct()` manually tears down the same resource categories in reverse-style groups: stream encoder children, HPO encoders, DSCs, MPC, HUBBUB, pipe resources, IRQs, DDC engines, OPPs, timing generators, writeback blocks, audio, clock sources, LUT/shaper resources, DP clock source, ABM, PSR, Replay, PG control, DCCG, and DIO.

Bandwidth validation uses `dcn35_validate_bandwidth()`, which wraps `dml2_validate()` in FPU guards and, for programming validation, calls `dcn35_decide_zstate_support()`. DML pipe population is routed to `dcn35_populate_dml_pipes_from_context_fpu()` under the same FPU guard.

## Dependencies

This implementation depends on Display Core resource infrastructure, generated DCN 3.6 register offset/mask headers, DCN35 block constructors, DCN36 IRQ service, DML2 wrapper code, DMUB ABM/PSR/Replay, DC state helpers, VM helper, and link encoder configuration. It also uses common DCN20/DCN30/DCN31/DCN32 helper functions for pipe allocation, stream/context mutation, writeback, DSC, 3D LUT, and tiling.

## Integration Points

The file integrates into the family-specific resource selection path through `dcn36_create_resource_pool()`. The populated callback table is consumed by mode validation, stream creation/removal, pipe allocation, link encoder assignment, panel control creation, writeback setup, and DML2 validation. Its register tables are consumed by block-specific constructors such as `hubbub35_construct()`, `hubp35_construct()`, `dpp35_construct()`, `dsc35_construct()`, `dccg35_create()`, and related encoder constructors.

## Risks

The DCN36 implementation inherits many DCN35 assumptions, so subtle hardware differences can be missed if only register offsets are changed. Static count assumptions must stay aligned with `res_cap_dcn36`, array sizes, and loops. Cleanup is manual and broad; new constructor allocations require destructor coverage. The file contains compatibility comments around DML initialization and TODO-style notes around request limits, which indicate validation behavior may depend on external DML maturity. Revision-gated sequential ONO and DP2 audio disabling are platform-sensitive behavior knobs.

## Test and Build Signals

Build confidence comes from successful compilation of the generated register macro use and all block constructor signatures. Runtime signals include successful DCN36 display initialization, no constructor failure logs, correct IRQ service creation, successful DML2 validation on AC and DC power contexts, working HPO DP and legacy stream encoder paths, AUX/I2C link detection, PSR/Replay availability, and clean teardown. Regression tests should cover pipe harvesting assumptions indirectly through four-pipe modes, DSC, ODM, writeback, DPIA disable debug mode, and bandwidth/z-state decisions.
