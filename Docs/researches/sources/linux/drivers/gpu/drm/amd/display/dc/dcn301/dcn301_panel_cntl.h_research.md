# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn301/dcn301_panel_cntl.h

## Purpose
This header defines the DCN301 panel-control register and field metadata plus the concrete panel-control object used by `dcn301_panel_cntl.c`.

## Important APIs/Data Structures
`DCN301_PANEL_CNTL_REG_LIST` enumerates panel power sequencing and backlight PWM registers. `DCN301_PANEL_CNTL_MASK_SH_LIST` maps field names such as `PANEL_BLON`, `BL_PWM_PERIOD`, and `BL_PWM_REF_DIV` to generated shift/mask entries. `struct dcn301_panel_cntl` embeds `struct panel_cntl base` and stores pointers to `dce_panel_cntl_registers`, shift data, and mask data.

## Control Flow
There is no runtime control flow. Macro expansion defines the register surface used by the implementation and by ASIC resource construction code.

## Dependencies
It includes `panel_cntl.h` and `dce/dce_panel_cntl.h`, inheriting the common panel-control interface and the shared DCE panel register structure.

## Integration Points
The constructor prototype exposes DCN301 panel control to resource creation. The register list is consumed where the per-instance panel-control register tables are declared.

## Risks
The direct register implementation depends on all listed PWM and PWRSEQ fields being present and correctly mapped. Fields for group lock update pending and ignore-master-lock are declared even though the C file only uses the lock field, so future code must avoid assuming unused fields are validated by current behavior.

## Test/Build Signals
Build signals include successful expansion of all `SRIR` and field macros. Runtime validation should include panel power-state reads and backlight read/restore on hardware with DCN301 panel power sequencing.
