# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dmub_abm.c

## Purpose
- Implements the DMUB-backed Adaptive Backlight Management object wrapper for DC.
- Selects LCD/eDP-capable panels, exposes the generic `abm_funcs` table, and delegates LCD command details to `dmub_abm_lcd.c`.

## Important APIs/Data Structures
- `struct abm_funcs abm_funcs` provides the public ABM method table: init, set level, get backlight, init config, pause, save/restore, set pipe, and PWM backlight level.
- `abm_feature_support()` decides whether a `panel_inst` maps to one of the current eDP links and therefore supports LCD ABM.
- `dmub_abm_construct()`, `dmub_abm_create()`, and `dmub_abm_destroy()` manage the `struct dce_abm` allocation and base object setup.
- Wrapper methods such as `dmub_abm_set_level_ex()` and `dmub_abm_set_pipe_ex()` gate calls to the LCD implementation.

## Control Flow
- Creation allocates `struct dce_abm`, installs `abm_funcs`, stores register/shift/mask metadata, and marks `dmcu_is_running` false because DMUB is the command path.
- Level changes scan all possible eDP panel instances, build a panel mask for LCD-supported panels, and send one LCD ABM level command if at least one panel is present.
- Per-panel methods check `abm_feature_support()` before forwarding to LCD-specific functions.
- Current/target backlight getters disable idle optimizations before reading the LCD ABM hardware registers.
- Destroy frees the allocated DCE ABM object and nulls the caller's pointer.

## Dependencies
- Includes `dmub_abm.h`, `dmub_abm_lcd.h`, `dc.h`, `core_types.h`, `dmub_cmd.h`, `dc_dmub_srv.h`, and `dmub/dmub_srv.h`.
- Depends on `dc_get_edp_links()` and `MAX_NUM_EDP` to map logical panel instances to eDP links.
- Uses `struct dce_abm` and ABM register metadata from the DCE ABM layer.

## Integration Points
- Instantiates the ABM object used by DC display power and backlight management paths.
- Bridges generic ABM callbacks to DMUB firmware commands implemented in `dmub_abm_lcd.c`.
- Coordinates with DC idle optimization control when synchronous backlight reads are needed.

## Risks
- Panel instance mapping is index-based over `dc_get_edp_links()` output; multi-eDP ordering changes could affect which panel receives commands.
- Non-LCD or unsupported panels return false/no-op from most wrappers, so callers must handle feature absence.
- Backlight reads disable idle optimizations but do not restore them in this file, relying on broader DC policy to re-enable as appropriate.

## Test/Build Signals
- Build success confirms the ABM object matches the generic ABM function-table contract.
- Runtime signals include successful ABM level changes on eDP panels, correct panel-mask behavior on multi-eDP systems, and valid current/target backlight reads.
- Regression coverage should include no-eDP systems, single eDP, multi-eDP, save/restore, pause, and PWM level updates.
