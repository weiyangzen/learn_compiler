# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dmub_abm_lcd.c

## Purpose
- Implements LCD/eDP-specific DMUB ABM command sequences and local ABM register initialization.
- Handles backlight register reads, ABM level/pause/config/save-restore commands, pipe association, PWM level changes, and ABM event notification.

## Important APIs/Data Structures
- Public functions include `dmub_abm_init()`, `dmub_abm_set_level()`, `dmub_abm_init_config()`, `dmub_abm_set_pause()`, `dmub_abm_save_restore()`, `dmub_abm_set_pipe()`, `dmub_abm_set_backlight_level()`, and `dmub_abm_set_event()`.
- `union dmub_rb_cmd` is the command container for all DMUB ABM messages.
- Scratch memory at `dc->dmub_srv->dmub->scratch_mem_fb` is used to pass ABM configuration and save/restore payloads to firmware.
- `struct abm_save_restore` carries state across save/pause and restore/unpause operations.
- Local register macros address the `struct dce_abm` register, shift, and mask tables.

## Control Flow
- Initialization writes ABM histogram/sample-rate, coefficient, threshold, current/target/user backlight, and read-progress-clear registers, then sends a fractional PWM command to DMUB for all eDP panels.
- `dmub_abm_set_level()` builds a `DMUB_CMD__ABM_SET_LEVEL` command with level, command version, and panel mask, then waits for firmware execution.
- `dmub_abm_init_config()` flushes scratch memory, copies the IRAM/config payload into it, sends its GPU address and byte count to firmware, and waits.
- `dmub_abm_save_restore()` similarly copies state into scratch memory, sends a save/restore command, waits, then copies firmware-updated state back to the caller.
- Pipe, backlight, pause, and event setters build their corresponding DMUB command subtypes and execute them synchronously.

## Dependencies
- Includes `dmub_abm.h`, `dmub_abm_lcd.h`, `dce_abm.h`, `dc.h`, `dc_dmub_srv.h`, `dmub/dmub_srv.h`, `core_types.h`, `dm_services.h`, `reg_helper.h`, `fixed31_32.h`, and `atom.h`.
- Depends on DMUB command definitions and the DC helper `dc_wake_and_execute_dmub_cmd()`.
- Uses ABM register definitions supplied through `struct dce_abm`.

## Integration Points
- Called by the DMUB ABM wrapper in `dmub_abm.c` after panel-feature filtering.
- Integrates firmware command execution with local display hardware ABM registers.
- Shares DMUB scratch memory with other firmware-command paths, so calls assume serialized access at the DC/DMUB service level.

## Risks
- Scratch-memory payload sizes are trusted; callers must provide valid `bytes` values for config/state copies.
- Commands are synchronous and can add latency to display/backlight paths.
- Panel masks are derived by callers or local panel indices; wrong masks can target the wrong eDP panel.
- `dmub_abm_set_pause()` writes payload bytes through the `abm_set_level` union member header, which relies on overlapping command header layout.

## Test/Build Signals
- Build success confirms command structures and ABM register fields still match firmware headers.
- Runtime signals include correct backlight level reads, ABM level transitions, successful config load, save/restore preserving state, and no DMUB command timeout.
- Regression tests should cover fractional PWM enabled/disabled configuration, multi-panel masks, pause/unpause, pipe association, and PWM ramp parameters.
