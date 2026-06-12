# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce100/dce100_resource.c

## Purpose
This file constructs and validates the DCE10.0 Display Core resource pool, binding register tables to hardware blocks such as timing generators, stream/link encoders, memory inputs, transforms, IPPs, OPPs, AUX/I2C engines, clock sources, audio, DMCU, ABM, IRQ, and hardware sequencer objects.

## Important APIs/Data Structures
- Static register/shift/mask tables describe DCE10 IPP, transform, AUX/HPD/link encoder, stream encoder, panel, OPP, audio, clock source, DMCU, ABM, memory input, I2C, BIOS, and HWSEQ registers.
- `res_cap`, `plane_cap`, `debug_defaults`, and `config_defaults` define DCE100 resource and capability policy.
- Factory helpers create per-block objects, including `dce100_timing_generator_create()`, `dce100_stream_encoder_create()`, `dce100_link_encoder_create()`, `dce100_aux_engine_create()`, and `dce100_clock_source_create()`.
- Public functions include `dce100_create_resource_pool()`, `dce100_validate_bandwidth()`, `dce100_validate_global()`, `dce100_validate_plane()`, `dce100_add_stream_to_ctx()`, and `dce100_find_first_free_match_stream_enc_for_link()`.

## Control Flow
`dce100_create_resource_pool()` allocates a DCE110-style pool and calls `dce100_resource_construct()`. Construction sets BIOS registers, selects DP and pixel clock sources based on firmware external clock support, creates global blocks, sets DC caps, creates pipe-local TG/MI/IPP/transform/OPP objects, creates AUX/I2C engines, initializes plane caps, calls generic `resource_construct()`, and constructs the hardware sequencer. Failure jumps to cleanup through `dce100_resource_destruct()`. Validation checks pixel clock bandwidth, one RGB plane per stream, and plane format support. Adding a stream maps pool resources, maps clock resources, then builds pipe hardware parameters and infoframes.

## Dependencies
The file includes many DCE and resource headers, generated DCE10/GMC register headers, `dm_services.h`, `reg_helper.h`, and `dce100_resource.h`. It depends on generic DCE110 resource infrastructure, BIOS firmware info, DC caps/debug structures, and resource mapping helpers.

## Integration Points
The `dce100_res_pool_funcs` table exposes resource operations to Display Core. Constructed objects are used by hardware sequencing, link management, validation, stream mapping, AUX/I2C access, and clock programming. `dce100_find_first_free_match_stream_enc_for_link()` integrates stream encoder allocation with link encoder preferred/analog engines and DP MST fallback.

## Risks
Construction has many allocation and register-table dependencies; partial failure must be cleaned up correctly. Capability values are hardcoded, including max planes, blanking, I2C speed, cursor size, and bandwidth defaults. Validation rejects video formats and multiple planes per stream, so callers must not expect newer multi-plane behavior. Stream encoder fallback is DP-specific and noted as a patch-up for non-DP cases.

## Test/Build Signals
Build signals include successful compilation against all generated register constants and DCE helper constructors. Runtime signals include successful resource-pool creation, no cleanup leaks on injected allocation failures, correct DP clock source selection from BIOS info, bandwidth rejection above max pixel clock, single-RGB-plane validation, and successful stream encoder allocation for preferred and DP MST fallback cases.
