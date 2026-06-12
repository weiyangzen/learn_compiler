# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/display_mode_lib.c

## Purpose
This file initializes `display_mode_lib` instances for supported DML projects and provides DML debug logging helpers. It is the dispatcher that selects the correct version-specific validate, recalculate, and RQ/DLG callback functions.

## Important APIs/data structures
The file defines static `struct dml_funcs` tables for DML20, DML20v2, DML21, DML30, DML31, DML314, and DML32. Public functions are `dml_init_instance`, `dml_get_status_message`, `dml_log_pipe_params`, and `dml_log_mode_support_params`.

`dml_init_instance` copies SoC and IP bounding boxes into `struct display_mode_lib`, records the project enum, and assigns the function table. DML32 uses the v2 callback slots `rq_dlg_get_dlg_reg_v2` and `rq_dlg_get_rq_reg_v2`, while earlier projects use the older callback slots.

## Control flow
Initialization is a project switch: each `DML_PROJECT_*` case assigns the corresponding static callback table, with DCN31 and DCN315 sharing callbacks. Unknown projects fall through without assigning new callbacks. `dml_get_status_message` maps selected validation enum values to strings and returns `"Unknown Status"` by default.

The two logging helpers iterate pipe arrays or voltage states and print selected nested fields. `dml_log_pipe_params` walks each pipe's source, destination, scaler, output, and clock config structs. `dml_log_mode_support_params` walks from `mode_lib->vba.soc.num_states` down to zero and prints support booleans from VBA state arrays.

## Dependencies
The file includes version-specific DML and RQ/DLG headers from dcn20 through dcn32 plus `dml_logger.h`. It depends on `display_mode_lib.h`, `display_mode_structs.h`, `display_mode_enums.h`, and all project-specific validate/recalculate/register functions.

## Integration points
All DCN FPU bounding-box code calls `dml_init_instance` after preparing SoC/IP parameters. Validation and resource programming code then calls through `mode_lib->funcs`. The logging helpers support debug traces for DML pipe inputs and support decisions.

## Risks
The default branch leaves `lib->funcs` unchanged, so callers must pass a known project or clear the struct before use. `dml_get_status_message` does not map every validation enum currently defined. Logging directly indexes VBA arrays by `num_states` down to zero, so inconsistent state counts can produce bad debug output even if validation itself is elsewhere.

## Test/build signals
Compilation/linking catches missing project-specific symbols. Runtime signals include successful mode validation through the selected function table, non-null callback behavior for each project, and DML debug output matching the pipe state passed to validation.
