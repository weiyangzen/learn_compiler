# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn31/dcn31_hubp.c

## Purpose
This source implements the DCN 3.1 HUBP specialization. It mostly reuses DCN2/DCN3 HUBP behavior while adding unbounded request mode, soft reset, extended blank programming, and DET allocation error status reporting.

## Important APIs/Data Structures
Exported functions are `hubp31_set_unbounded_requesting`, `hubp31_soft_reset`, `hubp31_program_extended_blank_value`, `hubp31_get_det_config_error`, and `hubp31_construct`. The private `dcn31_hubp_funcs` table binds the common `struct hubp_funcs` interface to inherited helpers such as `hubp3_program_surface_flip_and_addr`, `hubp3_program_surface_config`, `hubp3_setup`, `hubp2_cursor_set_attributes`, `hubp3_read_state`, and DCN31-specific setters.

## Control Flow
Most operations are direct register writes. `hubp31_set_unbounded_requesting` writes `HUBP_UNBOUNDED_REQ_MODE` and forces `CURSOR_REQ_MODE` to `1`. `hubp31_soft_reset` updates `HUBP_SOFT_RESET`. Extended blank programming writes `MIN_DST_Y_NEXT_START`. DET config error reads `HUBP_SEG_ALLOC_ERR_STATUS`. Construction initializes function pointers, context, register pointers, instance id, and default OPP/MPCC ids.

## Dependencies
It depends on `dm_services.h`, `dce_calcs.h`, `reg_helper.h`, `basics/conversion.h`, and `dcn31_hubp.h`. Register access is through `REG_UPDATE`, `REG_GET`, and the local `REG`, `CTX`, and `FN` macros over `struct dcn20_hubp`.

## Integration Points
The constructor is called by DCN31 resource construction to install this generation's HUBP function table. The functions are also reused by later HUBP generations, including DCN32/DCN35/DCN42, for soft reset, unbounded requesting, and extended blank behavior.

## Risks
Forcing `CURSOR_REQ_MODE` when enabling unbounded requesting can affect cursor fetch timing. The soft reset path has no polling or sequencing in this file, so callers must handle timing and surrounding pipe state. DET allocation error is a raw register status read; interpretation and clearing are outside this implementation.

## Test/Build Signals
Build should confirm that the DCN31 mask list exposes `HUBP_UNBOUNDED_REQ_MODE`, `CURSOR_REQ_MODE`, `HUBP_SOFT_RESET`, `MIN_DST_Y_NEXT_START`, and `HUBP_SEG_ALLOC_ERR_STATUS`. Runtime signals include successful HUBP construction, stable blank/update behavior, valid DET error reporting, and no cursor fetch regressions when unbounded requesting is toggled.
