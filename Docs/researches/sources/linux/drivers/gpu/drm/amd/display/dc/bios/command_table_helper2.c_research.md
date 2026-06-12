# Research: sources/linux/drivers/gpu/drm/amd/display/dc/bios/command_table_helper2.c

## Purpose
`command_table_helper2.c` provides shared translation helpers for the newer ATOM firmware parser path. It selects helper tables for DCE/DCN versions and maps Display Core IDs into `atomfirmware.h`/ObjectID constants.

## Important APIs/Data Structures
Exports include `dal_bios_parser_init_cmd_tbl_helper2`, `dal_cmd_table_helper_controller_id_to_atom2`, `dal_cmd_table_helper_transmitter_bp_to_atom2`, `dal_cmd_table_helper_encoder_mode_bp_to_atom2`, `dal_cmd_table_helper_clock_source_id_to_ref_clk_src2`, and `dal_cmd_table_helper_encoder_id_to_atom2`. The selected object is still `struct command_table_helper`.

## Control Flow
The initializer switches over DCE and DCN versions. Older DCE generations reuse legacy helper tables; DCE11.2, DCE12.x, and DCN versions route to `dal_cmd_tbl_helper_dce112_get_table2`. The default also assigns the DCE112 table but returns `false`, giving callers a fallback table while signaling unsupported version. Translation functions map controllers, transmitters, signal modes, reference clocks, and encoder IDs with debug breaks on invalid inputs.

## Dependencies
The file depends on `dm_services.h`, `ObjectID.h`, `atomfirmware.h`, `bios_parser_types.h`, and `command_table_helper2.h`. It reuses legacy helper providers for older generations and the DCE112 helper2 provider for firmware/DCN paths.

## Integration Points
`command_table2.c` uses these helpers to populate firmware command parameter structures. The helper table selected here determines how encoder, transmitter, clock, HPD, and color-depth fields are encoded for firmware commands and DMUB-adjacent flows.

## Risks
Several mappings differ from the legacy helper: underlay controller support is commented out, DCPLL reference clock support is commented out, and virtual encoders map to no object. The default unsupported-version path returns a usable-looking helper pointer while returning `false`, so caller behavior must check the boolean if version support matters.

## Test/Build Signals
Build signals are compilation of firmware parser paths across DCE/DCN version constants. Runtime signals require checking command execution on DCE11.2/DCE12/DCN hardware and ensuring unsupported versions fail predictably rather than silently using mismatched translations.
