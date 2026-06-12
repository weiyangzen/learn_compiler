# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dmub_replay.c

## Purpose
- Implements DMUB-backed Panel Replay control for DC.
- Sends Replay firmware commands, copies link/pipe context to firmware, controls enablement and power optimization, configures coasting vtotal, and queries Replay residency/state.

## Important APIs/Data Structures
- `struct dmub_replay_funcs replay_funcs` exposes state, enable, copy settings, power optimization, coasting vtotal, residency, combined power/coasting, and general command callbacks.
- `dmub_replay_copy_settings()` fills `struct dmub_cmd_replay_copy_settings_data` from `struct dc_link`, `struct replay_context`, active pipe resources, DPCD PR info, ALPM configuration, FEC/DSC state, and debug flags.
- `dmub_replay_send_cmd()` maps `enum replay_FW_Message_type` values to specific Replay DMUB command payloads.
- GPINT commands are used by `dmub_replay_get_state()` and `dmub_replay_residency()`.
- `dmub_replay_create()` and `dmub_replay_destroy()` manage object lifecycle.

## Control Flow
- Creation allocates the object, stores the DC context, and installs the function table.
- State queries send `DMUB_GPINT__GET_REPLAY_STATE`, retry invalid states up to 1000 times, and assert on persistent failure.
- Enable/disable sends `DMUB_CMD__REPLAY_ENABLE` with a panel instance and enable flag, then optionally polls state until firmware enters or exits Replay.
- Copy settings scans active pipes for an eDP stream on the target link, fills hardware instance IDs and Replay policy fields, applies a TPS3 wake workaround for selected DSC/FEC-capable sinks, and sends the copy-settings command.
- Residency queries encode panel instance, mode, revision, and start flag into a GPINT parameter, retrying a bounded number of times before returning zero.
- General command dispatch builds one of several subcommands for timing sync, frame-update timer, pseudo vtotal, adaptive sync SDP disable, or generic subtype/parameter messages.

## Dependencies
- Includes `dc.h`, `link_service.h`, `dc_dmub_srv.h`, `dmub/dmub_srv.h`, `core_types.h`, and `dmub_replay.h`.
- Depends on current DC resource context, link service LTTPr count callback, DPCD panel replay/FEC/DSC capability fields, ALPM debug settings, and DMUB command definitions.
- Uses `dc_wake_and_execute_dmub_cmd()` and `dc_wake_and_execute_gpint()` for firmware communication.

## Integration Points
- Used by Replay management code through `struct dmub_replay_funcs`.
- Integrates with eDP link configuration, FEC/DSC status, ALPM/AUX-less low-power settings, and firmware residency accounting.
- Mirrors some PSR-style panel workaround behavior for selected sink IDs and strings.

## Risks
- `dmub_replay_copy_settings()` scans a fixed `MAX_PIPES` and chooses the first matching eDP pipe, which is fragile for future multi-eDP or pipe-split cases.
- Enable/disable wait loops can busy-wait up to about 500 ms and assert on timeout.
- `dmub_replay_set_coasting_vtotal()` ignores `panel_inst`, so command targeting depends entirely on firmware interpretation of the payload.
- General command dispatch has no return status, and unsupported/null inputs are silent no-ops.
- Sink-specific workaround matching must remain aligned with firmware and panel behavior.

## Test/Build Signals
- Build success validates Replay command structures, enum names, and callback signatures.
- Runtime signals include valid Replay state transitions, no timeout assertions, correct residency counters, stable ALPM behavior, and successful coasting vtotal/power optimization commands.
- Regression coverage should include Replay enable/disable with wait, AUX-less ALPM configuration, FEC/DSC panels, residency modes, timing sync commands, and adaptive sync SDP disable.
