# Research: sources/linux/drivers/input/misc/sc27xx-vibra.c

## Purpose
Spreadtrum SC27xx PMIC vibrator driver. It exposes a rumble input device and toggles vibrator power-down bits in PMIC registers.

## Important APIs/Data Structures
`struct sc27xx_vibra_data` describes chip-specific bit masks for current calibration and power-down controls. `struct vibra_info` stores input, work, regmap, match data, register base, strength, and enabled state. It uses memless FF `FF_RUMBLE`.

## Control Flow
Probe gets match data, parent regmap, base address from `reg`, allocates input, initializes optional current-driver calibration, creates memless FF, and registers input. Play stores weak magnitude and schedules work. Work enables the LDO and sleep power by clearing power-down bits when strength is nonzero, or sets those bits when strength reaches zero. Close cancels work and disables if active.

## Dependencies
Depends on parent regmap, OF compatibles `sprd,sc2721-vibrator`, `sprd,sc2730-vibrator`, `sprd,sc2731-vibrator`, a `reg` property, and input FF.

## Integration Points
The driver is an MFD child of SC27xx PMICs. Userspace controls it through force-feedback rumble effects.

## Risks
The driver treats rumble strength as on/off only; magnitude is not used for intensity. Regmap update errors during enable/disable are ignored. Only weak magnitude is read, so userspace using strong-only rumble may not activate the motor.

## Test/Build Signals
Build requires regmap/input FF. Runtime checks are OF match data selection, calibration bit programming where applicable, weak rumble enabling, zero rumble disabling, and close-time shutdown.
