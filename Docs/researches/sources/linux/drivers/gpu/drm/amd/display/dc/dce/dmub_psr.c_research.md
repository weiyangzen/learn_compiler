# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dmub_psr.c

## Purpose
- Implements the DMUB-backed Panel Self Refresh control object for DC.
- Sends PSR firmware commands, queries PSR state/residency through GPINT, copies hardware context to firmware, and handles PSR-specific panel workarounds.

## Important APIs/Data Structures
- `struct dmub_psr_funcs psr_funcs` exposes copy settings, enable, get state, set level, force static, residency, sink vtotal, and power optimization callbacks.
- `convert_psr_state()` maps raw DMCUB PSR state values to DC-facing `enum dc_psr_state`.
- `dmub_psr_copy_settings()` fills `struct dmub_cmd_psr_copy_settings_data` from `struct dc_link`, `struct psr_context`, and active `struct pipe_ctx`.
- `dmub_psr_set_version()`, `dmub_psr_enable()`, `dmub_psr_set_level()`, and related helpers build `union dmub_rb_cmd` PSR subcommands.
- `dmub_psr_create()` and `dmub_psr_destroy()` allocate and release the PSR object.

## Control Flow
- Creation installs the PSR function table and DC context.
- State queries send `DMUB_GPINT__GET_PSR_STATE`, convert the firmware state, retry invalid replies up to 1000 times, and assert on persistent invalid state.
- Enabling/disabling sends a PSR enable/disable command and optionally polls state every 500 microseconds until firmware leaves or returns to state 0.
- Copy settings locates the eDP pipe for the link, sets PSR firmware version, programs link encoder DPHY fast training and secondary packet behavior, fills hardware instance IDs and policy fields, applies sink-specific workarounds, then sends `DMUB_CMD__PSR_COPY_SETTINGS`.
- Residency queries encode panel instance and residency mode into a GPINT parameter and wait for a reply.

## Dependencies
- Includes `dmub_psr.h`, `dc.h`, `dc_dmub_srv.h`, `dmub/dmub_srv.h`, and `core_types.h`.
- Depends on current DC state resource context, link encoder PSR callbacks, DPCD sink capability fields, FEC/DSC state, debug flags, and DMUB command definitions.
- Uses `dc_wake_and_execute_dmub_cmd()` and `dc_wake_and_execute_gpint()` as firmware communication primitives.

## Integration Points
- Used by DC PSR management code through the `dmub_psr_funcs` table.
- Coordinates with link encoder programming before handing PSR context to firmware.
- Shares hardware-lock policy through copied debug flags and PSR context, and influences power features such as SMU/multidisplay optimizations.
- Encodes panel-specific workarounds based on sink device IDs and sink device strings.

## Risks
- `dmub_psr_copy_settings()` scans only `MAX_PIPES` and breaks at the first eDP pipe, with a TODO for multi-eDP support.
- Polling loops use busy `udelay()` because callers may be at high IRQ levels; failures can still block for up to about 500 ms.
- Sink workarounds are exact ID/string matches; incomplete matching can regress specific panels.
- The command payload combines many hardware instance IDs and debug policy fields, making stale `pipe_ctx` or link state hazardous.

## Test/Build Signals
- Build success confirms PSR command layouts, link fields, and function-table signatures still match headers.
- Runtime signals include valid PSR state transitions, no 1000-retry assertions, correct residency reporting, successful PSR with FEC/DSC combinations, and no panel wake/blank artifacts.
- Regression coverage should include PSR1, PSR SU, enable/disable with wait, force static, power optimization changes, sink vtotal updates, and known TCON workaround panels.
