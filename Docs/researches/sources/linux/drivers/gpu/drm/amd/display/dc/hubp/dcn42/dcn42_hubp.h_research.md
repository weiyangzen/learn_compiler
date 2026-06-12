# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn42/dcn42_hubp.h

## Purpose
This header defines DCN 4.2 HUBP field additions and public APIs. It builds from DCN35 and adds 3DLUT fetch/load fields using DCN42's R/G/B crossbar naming and MPC-width control.

## Important APIs/Data Structures
`HUBP_MASK_SH_LIST_DCN42(mask_sh)` expands `HUBP_MASK_SH_LIST_DCN35` and appends 3DLUT FL config, bias/scale, control, address, DLG parameter, `HUBP_3DLUT_MPC_WIDTH`, and `HUBP_3DLUT_CROSSBAR_SEL_B/G/R` fields. The file forward-declares `struct dml2_display_rq_regs` and declares construction, 3DLUT crossbar/config programming, state readback, requestor programming, and DML2 setup.

## Control Flow
There is no executable control flow. The macro list and prototypes define the available hardware-facing surface for the DCN42 implementation.

## Dependencies
It includes `dcn35/dcn35_hubp.h`, inheriting DCN35/DCN32/DCN31/DCN30 field surfaces. The prototypes require DC color-management LUT types, DML2 per-pipe register sets, global sync programming, and CRTC timing types supplied through included lower-level headers.

## Integration Points
DCN42 resource/register construction consumes the mask list. `dcn42_hubp.c` consumes the prototypes and installs them into its `struct hubp_funcs`. The file also bridges DCN42 with DML2 timing/requestor programming and 3DLUT DMA configuration.

## Risks
Because DCN42 expands DCN35 rather than DCN401, developers must verify that inherited fields line up with actual DCN42 register specs. The 3DLUT crossbar field names are not the same as DCN401's Y/CB/CR names, so shared code must choose the right field set.

## Test/Build Signals
Compilation of DCN42 register tables should prove the field names exist. Runtime signals include successful 3DLUT FL programming, correct readback of MPC width and R/G/B crossbar fields, and successful DML2 setup through `hubp42_setup`.
