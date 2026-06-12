# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce120/dce120_resource.c

## Purpose
`dce120_resource.c` implements the resource pool for DCE 12.0/Vega-family display hardware, including Vega20-specific handling. It updates the DCE112 pattern for SOC15 register access, DCE12 register lists, HBR3-capable link encoders, pipe harvesting, PSP panel mode support, and OEM I2C service creation.

## Important APIs and Data Structures
- Public constructor: `dce120_create_resource_pool(num_virtual_links, dc)`.
- `dce120_res_pool_funcs` uses local create/destroy functions while reusing `dce112_validate_bandwidth()`, `dce112_add_stream_to_ctx()`, DCE100 plane validation, and DCE110 stream encoder matching.
- `res_create_funcs` and `dce121_res_create_funcs` differ mainly in HWSEQ register sets, with the latter used for Vega20.
- `read_pipe_fuses()` reads disabled DCE12 pipe bits from `mmCC_DC_PIPE_DIS`.
- Static register/shift/mask tables cover DCE12 IPP, transform, OPP, mem input, link/stream encoders, DMCU, ABM, AUX/I2C, audio, clock sources, panel control, and HWSEQ.
- `link_enc_feature` advertises 600 MHz HDMI, YCbCr420 support for HDMI, HBR2/HBR3, TPS3, and TPS4.

## Control Flow
Creation allocates the DCE110-style pool wrapper, then `dce120_resource_construct()` assigns BIOS registers, caps, and DC capability defaults. It creates six combo PHY PLLs plus a DP DTO, DMCU, ABM, DCE120 IRQ service, and then iterates pipe instances. On Vega20 it reads pipe fuses and skips disabled hardware instances while compacting valid resources into pool indices. AUX and I2C engines are created per DDC, valid pipe counts are finalized, generic `resource_construct()` is called with the correct HWSEQ creation functions, the hardware sequencer is built, plane caps are filled, bandwidth state is initialized from PPLIB, and optional OEM I2C DDC service is created.

Stream addition and bandwidth validation are inherited from DCE112 through the callback table. Destruction frees the same object families plus the optional OEM DDC service.

## Dependencies
This file depends on SOC15 register access, DCE12 offset/mask headers, Vega/NBIO/MMHUB offsets, DCE112 and DCE110 resource helpers, DCE100 plane validation, DCE120 timing generator and HWSEQ code, DCE shared display block constructors, DCE120 IRQ service, PPLIB clock/watermark APIs, generic resource construction, and link service DDC creation.

## Integration Points
- Resource factory for DCE12 display hardware.
- Reuses DCE112 stream/clock mapping and bandwidth validation rather than defining its own top-level mapping.
- Integrates with `dc->link_srv` for OEM I2C devices advertised by BIOS.
- Updates `dc->caps.psp_setup_panel_mode`, bandwidth tables, and PPLIB watermark ranges.

## Risks
- Pipe harvesting compacts resources into index `j`; several failure checks refer to `ipps[i]` and `transforms[i]` after assigning index `j`, which is fragile when fuses skip instances.
- The fallback memory clock loop initializes `mem_clks` while iterating to `eng_clks.num_levels`, which risks writing beyond the intended memory-level count if the arrays differ.
- DCE120 destruction destroys IRQ service inside the per-pipe loop, so repeated loop iterations after IRQ destruction rely on pointer behavior and may be error-prone.
- SOC15 base/index macros and register tables must match ASIC-specific offsets, especially for Vega20 HWSEQ variants.

## Test/Build Signals
- Build signals include successful SOC15/DCE12 register macro expansion and linkage to DCE112 helper symbols.
- Runtime smoke signals include valid pipe count after fuse filtering, no allocation failures, successful Vega20 HWSEQ selection, bandwidth validation success, PPLIB watermark notifications, and OEM I2C creation only when BIOS reports it.
