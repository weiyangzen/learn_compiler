# Research: sources/linux/drivers/gpu/drm/amd/display/dc/bios/command_table.c

## Purpose
`command_table.c` implements the legacy ATOM BIOS command-table dispatch layer for AMD Display Core. It probes BIOS table revisions, installs the supported callbacks into `struct cmd_tbl`, converts Display Core parameters into legacy ATOM parameter blocks, and executes BIOS tables for encoder, transmitter, pixel-clock, CRTC, DAC, spread-spectrum, display-PLL, power-gating, and DCE-clock operations.

## Important APIs/Data Structures
The public entry point is `dal_bios_parser_init_cmd_tbl(struct bios_parser *bp)`, which fills `bp->cmd_tbl` function pointers. The file relies on `struct bios_parser`, `struct cmd_tbl`, `struct command_table_helper`, and many `bp_*` parameter structures such as `bp_encoder_control`, `bp_transmitter_control`, `bp_pixel_clock_parameters`, and `bp_set_dce_clock_parameters`. The key macros are `EXEC_BIOS_CMD_TABLE`, `BIOS_CMD_TABLE_REVISION`, and `BIOS_CMD_TABLE_PARA_REVISION`, which hide ATOM table lookup and execution.

## Control Flow
Initialization calls a sequence of `init_*` functions. Each one reads firmware/content revision pairs and selects a versioned static implementation, leaving unsupported callbacks unset. Runtime callbacks validate or translate Display Core enums through `bp->cmd_helper`, populate ATOM structures with little-endian fields where required, execute the matching BIOS command table, and return `BP_RESULT_OK`, `BP_RESULT_BADINPUT`, `BP_RESULT_UNSUPPORTED`, or firmware execution status. Several paths have per-revision implementations, for example `encoder_control_digx_v3/v4/v5`, `transmitter_control_v2/v3/v4/v1_5/v1_6`, `set_pixel_clock_v3/v5/v6/v7`, and `select_crtc_source_v1/v2/v3`.

## Dependencies
This file depends on `dm_services.h`, `amdgpu.h`, legacy `atom.h`, `bios_parser_interface.h`, `command_table.h`, `command_table_helper.h`, `bios_parser_helper.h`, and `bios_parser_types_internal.h`. It also depends indirectly on per-DCE helper tables selected by `command_table_helper.c`.

## Integration Points
The BIOS parser owns the initialized `cmd_tbl`; higher display code calls those callbacks through `dc_bios->funcs` or parser wrappers when programming display hardware. The helper table is the architecture-specific translation boundary between DC enums and ATOM constants. Clock-manager code later reaches this layer through BIOS functions such as program-display-engine-PLL and set-DCE-clock.

## Risks
The file encodes many revision-specific ABI layouts; selecting the wrong function for a BIOS revision can corrupt parameters or silently program the wrong block. Defaults often fall back to zero, invalid PLLs, or CRT/DVI-like modes after `BREAK_TO_DEBUGGER`, which is risky outside debug builds. Pixel clock unit conversions between kHz, 10 kHz, and 100 Hz are repeated and must stay aligned with the target table revision.

## Test/Build Signals
There are no local unit tests. Build coverage comes from compiling the AMD display driver with legacy ATOM BIOS support, including `CONFIG_DRM_AMD_DC_SI` paths when Southern Islands support is enabled. Runtime confidence requires hardware/VBIOS coverage across the table revisions handled by each `init_*` dispatcher.
