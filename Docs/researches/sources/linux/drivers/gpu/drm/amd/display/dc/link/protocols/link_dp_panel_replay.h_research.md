# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_panel_replay.h

## Purpose
`link_dp_panel_replay.h` declares Panel Replay setup and control helpers used by DP link code and HPD/replay recovery paths.

## Important APIs/Data Structures
The exported functions are `dp_setup_replay`, `dp_pr_get_panel_inst`, `dp_pr_enable`, `dp_pr_copy_settings`, `dp_pr_update_state`, `dp_pr_set_general_cmd`, and `dp_pr_get_state`. The prototypes expose `struct dc_link`, `struct dc_stream_state`, `struct dc`, `struct replay_context`, and DMUB PR command payload structures.

## Control Flow
The header has no executable flow. It separates replay setup, panel instance discovery, activation, settings copy, state update, generic command submission, and state query as independent call surfaces.

## Dependencies
It includes `link_service.h`, which supplies the display-core link, stream, replay context, and DMUB payload declarations needed by consumers.

## Integration Points
The interface is used by replay setup paths and by HPD IRQ handling that disables and re-enables replay after sink-reported errors. DMUB-facing control code uses the same prototypes to keep replay state synchronized with firmware.

## Risks
The header does not express preconditions such as SST-only panel instance lookup, a valid current pipe, or DMUB replay support. Callers must also handle false returns from setup and control helpers when link, stream, or panel mapping is missing.

## Test/Build Signals
Compile-time signals are prototype consistency and availability of replay DMUB types. Runtime signals include successful setup, enable/disable, state update, general command execution, and state query for supported replay panels.
