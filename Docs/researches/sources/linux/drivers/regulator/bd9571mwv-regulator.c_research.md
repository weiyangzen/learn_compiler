# Research: sources/linux/drivers/regulator/bd9571mwv-regulator.c

## Purpose
This file implements regulator support for ROHM BD9571MWV-M and BD9574MWF-M PMICs. It exposes voltage monitor/control rails through the regulator framework and adds optional DDR backup-power mode management for suspend/resume.

BD9574 support is intentionally narrower: probe registers only the DVFS regulator for that chip type.

## Important APIs and Data Structures
- `struct bd9571mwv_reg` stores the parent regmap, DDR backup-mode configuration, saved backup-mode state, and reset-mode policy flags.
- `enum bd9571mwv_regulators` identifies VD09, VD18, VD25, VD33, and DVFS.
- `BD9571MWV_REG()` builds `regulator_desc` entries with linear voltage metadata, VID registers, masks, and OF match names.
- `regulators[]` holds descriptors for AVS-controlled VD09, monitor-only VD18/VD25/VD33, and DVFS.
- Regulator ops are split into `avs_ops`, `reg_ops`, and `vid_ops` to reflect whether the rail can be set through AVS monitor-selected VID registers, set through DVFS control, or only read/listed.
- Under `CONFIG_PM_SLEEP`, sysfs attribute `backup_mode` and PM callbacks manage DDR backup mode.

## Control Flow
VD09 uses AVS monitor state. `bd9571mwv_avs_get_moni_state()` reads `BD9571MWV_AVS_SET_MONI`, and the AVS get/set voltage callbacks use that state to select the active `BD9571MWV_AVS_VD09_VID()` register.

DVFS voltage setting uses `bd9571mwv_reg_set_voltage_sel_regmap()`, which writes the selector to `BD9571MWV_DVFS_SETVID`. Voltage reading for DVFS uses the descriptor's monitor register through generic regmap get.

If sleep PM is enabled, `backup_mode_store()` parses a boolean sysfs value and, in reset-level mode, immediately updates the backup-mode keep-on bits. `bd9571mwv_suspend()` saves the current backup-mode register and enables the configured keep-on mode for reset-pulse mode. `bd9571mwv_resume()` restores the saved register.

`bd9571mwv_regulator_probe()` allocates state, gets the parent regmap, mirrors the parent OF node to the platform child, registers the applicable regulators, parses `rohm,ddr-backup-power`, validates reset mode properties, and optionally creates the `backup_mode` sysfs attribute.

## Dependencies
- Parent MFD regmap and chip type from ROHM MFD support.
- Register definitions from `linux/mfd/bd9571mwv.h`.
- ROHM chip type IDs from `linux/mfd/rohm-generic.h`.
- Regulator core linear voltage helpers and platform-device ID matching.
- Device tree properties `rohm,ddr-backup-power`, `rohm,rstbmode-level`, and `rohm,rstbmode-pulse`.

## Integration Points
- Platform IDs are `bd9571mwv-regulator` and `bd9574mwf-regulator`; the platform driver name is `bd9571mwv-regulator`.
- OF regulator children are expected under `regulators` with names such as `vd09`, `vd18`, and `dvfs`.
- The optional sysfs attribute is owned by the regulator platform device and removed in `.remove` when PM sleep support is compiled in.
- Suspend/resume hooks are attached through `DEV_PM_OPS` only under `CONFIG_PM_SLEEP`.

## Risks
- VD09 voltage access depends on the current AVS monitor state, so writes may affect a state-selected VID register rather than a single fixed register.
- The DDR backup-power sysfs and PM path interact with hardware reset mode. Invalid combinations of `rohm,rstbmode-level` and `rohm,rstbmode-pulse` are rejected, but board behavior still depends on correct DT policy.
- The driver does not check for a missing parent regmap before placing it in `config.regmap`; failure would surface during regmap use or regulator registration.
- BD9574 skips all non-DVFS descriptors, so shared board DTs must not assume the monitor rails are present for that chip.

## Test and Build Signals
- Build should cover both normal and `CONFIG_PM_SLEEP` configurations.
- Probe tests should verify BD9571 registers all descriptors and BD9574 registers only DVFS.
- DT validation should cover legal and illegal backup-power/reset-mode combinations.
- Runtime tests should exercise AVS VD09 voltage get/set across monitor states, DVFS selector writes, and suspend/resume restoration of backup-mode registers.
