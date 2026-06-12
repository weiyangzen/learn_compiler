# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.c

## Purpose
Initializes DCN 3.6 DMUB register metadata using the common DCN35 register structure and hardware operations. It adapts generated DCN 3.6 offset and mask headers to the DMUB service table.

## Important APIs/Data Structures
The exported API is `dmub_srv_dcn36_regs_init(struct dmub_srv *dmub, struct dc_context *ctx)`. It fills `dmub->regs_dcn35` by expanding `DMUB_DCN35_REGS()`, `DMCUB_INTERNAL_REGS()`, and `DMUB_DCN35_FIELDS()`.

## Control Flow
The initializer performs three linear macro-expansion passes: offsets, masks, and shifts. Register base resolution comes from `ctx->dcn_reg_offsets[seg]`.

## Dependencies
Includes `dmub_srv.h`, `dmub_reg.h`, `dmub_dcn36.h`, and generated `dcn_3_6_0_offset.h` / `dcn_3_6_0_sh_mask.h`. It depends on a valid `dc_context` provided before DMUB register access.

## Integration Points
`dmub_srv.c` installs this function as `init_reg_offsets` for `DMUB_ASIC_DCN36`. All runtime operations then use common DCN35 callbacks against the DCN36-populated register table.

## Risks
DCN36 behavior is assumed compatible with DCN35 operation sequences. Any hardware difference not expressible as offset/mask/shift metadata would require additional callbacks.

## Test/Build Signals
Build failures indicate generated header drift or macro name mismatches. Runtime signals include successful DCN36 DMUB boot, correct window programming, mailbox use, GPINT flow, and diagnostics through DCN35 common code.
