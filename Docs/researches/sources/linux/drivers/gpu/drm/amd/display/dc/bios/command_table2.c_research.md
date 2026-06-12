# Research: sources/linux/drivers/gpu/drm/amd/display/dc/bios/command_table2.c

## Purpose
`command_table2.c` implements the newer firmware-parser command-table layer for ATOM firmware tables. It supports modern DCE/DCN command layouts and routes selected operations through DMUB/DMCUB helpers when firmware offload is available.

## Important APIs/Data Structures
The public initializer is `dal_firmware_parser_init_cmd_tbl(struct bios_parser *bp)`. The file fills the `struct cmd_tbl` declared in `command_table2.h` with callbacks for encoder/transmitter control, pixel clocks, CRTC timing/enabling, external encoder control, display power gating, DCE clock programming, SMU clock queries, and LVTMA control. Important helper paths include `encoder_control_dmcub`, `transmitter_control_dmcub`, `set_pixel_clock_dmcub`, `enable_disp_power_gating_dmcub`, and `enable_lvtma_control_dmcub`.

## Control Flow
Initialization selects callbacks based on ATOM firmware table revisions using `BIOS_CMD_TABLE_REVISION` and falls back to explicit unsupported functions when needed. Runtime callbacks translate Display Core parameters through `command_table_helper2`, populate `atomfirmware.h` parameter structures, and either execute BIOS command tables or send DMCUB commands for supported panels/PHY operations. `get_link_by_phy_id` maps PHY IDs back to `dc_link` instances for transmitter control decisions.

## Dependencies
This file depends on `dm_services.h`, `ObjectID.h`, `atomfirmware.h`, legacy `atom.h`, `bios_parser_interface.h`, `command_table2.h`, `command_table_helper2.h`, `bios_parser_helper.h`, `bios_parser_types_internal2.h`, `amdgpu.h`, `dc_dmub_srv.h`, and `dc.h`. It bridges parser internals, firmware table definitions, and DMUB service interfaces.

## Integration Points
The initialized table is used by the firmware BIOS parser for DCN-era hardware. It integrates with link encoder setup, panel power sequencing, clock-manager DCE clock calls, DMUB firmware services, and `dc_link` discovery. The fallback callbacks preserve a common parser API even when a firmware command is unavailable.

## Risks
This layer crosses several firmware ABIs: ATOM firmware tables, legacy ATOM constants, and DMUB command payloads. Wrong table revision gating, wrong PHY-to-link mapping, or incorrect color-depth/deep-color conversion can produce display bring-up failures. Fallback functions can hide missing command support until a runtime path depends on the operation.

## Test/Build Signals
There are no local unit tests. Build signals include successful compilation with modern DCN headers and DMUB service support. Runtime validation needs VBIOS/firmware combinations that exercise command-table execution and DMCUB offload paths for encoder, transmitter, pixel clock, power gating, and LVTMA control.
