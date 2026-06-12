# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn10/dcn10_resource.c

## Purpose
`dcn10_resource.c` implements the resource pool for first-generation DCN hardware, including Raven/Raven2 handling. It moves beyond DCE pipe blocks by creating DCN HUBP, DPP, OPP, OPTC, MPC, HUBBUB, DIO, DML, and SMU-related resources while still reusing selected DCE services for clock sources, audio, AUX/I2C, ABM, DMCU, and panel control.

## Important APIs and Data Structures
- Public constructor: `dcn10_create_resource_pool(init_data, dc)`.
- Public helpers: `dcn10_find_first_free_match_stream_enc_for_link()`, `dcn10_get_vstartup_for_pipe()`, and `dcn10_get_default_tiling_info()`.
- `struct dcn10_resource_pool` embeds `struct resource_pool base`.
- `dcn10_res_pool_funcs` installs DCN-specific destroy, validation, secondary-pipe acquisition, stream addition, tiling, VSTARTUP, DCC-capability, and stream-encoder matching callbacks.
- `res_cap` and `rv2_res_cap` describe Raven and Raven2 resource counts.
- DCN block register tables describe stream/link encoders, IPP, OPP, DPP, MPC, OPTC, HUBP, HUBBUB, DIO, AUX/I2C, audio, ABM/DMCU, and clock sources.
- `cap_funcs` exposes DCC compression capability through HUBBUB.

## Control Flow
Creation starts in `dcn10_create_resource_pool()`, then `dcn10_resource_construct()` assigns BIOS registers and resource caps based on DCN version. It initializes DC caps, color pipeline caps, debug defaults, clock sources, DMCU, ABM, DML state, DCN IP/SOC defaults, PPLIB/SMU clock data, watermark ranges, and IRQ service. It reads pipe fuses, creates valid pipe resources in compacted pool order, creates AUX/I2C resources, updates pipe and MPCC counts, creates MPC/HUBBUB/DIO, calls generic `resource_construct()`, builds the DCN10 HW sequencer, fills plane caps, and installs DCC cap callbacks.

Stream addition maps pool resources, uses `resource_map_phy_clock_resources()` from the DCE112 path, and builds pixel-clock/pipe parameters. Secondary plane acquisition uses a free secondary pipe and binds HUBP/IPP/DPP/MPCC resources to the head stream. Bandwidth validation runs inside `DC_FP_START()`/`DC_FP_END()` and calls `dcn_validate_bandwidth()`. Global validation enforces no more than two planes per stream, disables MPO on multi-display configurations, and rejects a known single-channel-memory 4K downscale/DCC-disabled underflow scenario.

Destruction frees DCN stream encoders, MPC, HUBBUB, DIO, per-pipe OPP/DPP/IPP/HUBP/TG resources, DDC resources, audio, clocks, ABM, DMCU, and PP SMU state.

## Dependencies
Dependencies include DCN10 block constructors, DCN10 init/HWSEQ, DML and DCN FPU helpers, DCE112 clock mapping, DCE110 resource helpers, DCE audio/clock/AUX/I2C/ABM/DMCU services, SOC15/NBIO/MMHUB/DCN register headers, PPLIB clock APIs, SMU functions, generic resource construction, and DC core validation/resource helpers.

## Integration Points
- Resource factory for DCN 1.0/1.01 hardware.
- Integrates with DML through `dml_init_instance()`, `dcn10_resource_construct_fp()`, `dcn_bw_sync_calcs_and_dml()`, and bandwidth validation.
- Integrates with PPLIB/SMU by reading FCLK/DCFCLK voltage tables, updating bandwidth data, and notifying watermark ranges.
- Exposes DCC capability to the DC cap function table via HUBBUB.
- Supports USB4 DPIA preferred stream encoder selection in addition to physical link encoder preference.

## Risks
- Several operations require FPU guard macros; calling DCN bandwidth or construction FP helpers outside the guarded regions would be unsafe in kernel contexts.
- Pipe fuse compaction requires all per-pipe resources and DML max DPP values to stay synchronized.
- Global validation encodes hardware workarounds and MPO policy; changes can reintroduce underflow cases or over-restrict valid configurations.
- Clock-data verification only checks nonzero levels; failed PPLIB queries trigger debugger breaks but construction may depend on debug configuration.
- The destructor destroys IRQ service inside the per-pipe loop, mirroring a fragile pattern also seen in DCE120.

## Test/Build Signals
- Build signals include successful linkage with DCN10 block constructors, DML/FPU helpers, and DCE112 clock mapping.
- Runtime signals include DML initialization, valid PPLIB clock ingestion, watermark notification, correct pipe count after fuse filtering, DCC cap queries through HUBBUB, successful bandwidth validation, and expected failure codes for unsupported MPO or 4K underflow-risk configurations.
