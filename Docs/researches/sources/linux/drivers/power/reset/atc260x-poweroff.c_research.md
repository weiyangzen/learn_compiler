# Research: sources/linux/drivers/power/reset/atc260x-poweroff.c

## Purpose
Provides poweroff and restart handling for Actions Semi ATC260x PMIC variants.

## Important APIs/Data Structures
The private `struct atc260x_pwrc` carries device, regmap, variant-specific callbacks, and PMIC data. Important functions include `atc2603c_do_poweroff`, `atc2609a_do_poweroff`, `atc2603c_init`, `atc2609a_init`, `atc260x_pwrc_pm_handler`, `atc260x_pwrc_restart_handler`, and `atc260x_pwrc_probe`.

## Control Flow
Probe identifies the ATC260x variant, runs variant initialization, stores callbacks, and registers managed sys-off handlers for poweroff and restart. The handlers program the PMIC through regmap and may include delays or status handling needed by each chip.

## Dependencies
Depends on the ATC260x MFD core, regmap, power-supply/reboot headers, platform devices, and sys-off handlers.

## Integration Points
Built by `POWER_RESET_ATC260X` and bound as an MFD child. It connects PMIC-specific shutdown and reset commands to the generic kernel poweroff/restart paths.

## Risks
Variant callback selection is critical because register layouts differ. PMIC writes late in shutdown may fail if the parent MFD is suspended or inaccessible. Sys-off priority interactions matter when other board-level reset handlers exist.

## Test/Build Signals
Build with `MFD_ATC260X`. Test both ATC2603C and ATC2609A compatible paths, PMIC register programming, restart versus poweroff selection, and regmap error injection during sys-off callbacks.
