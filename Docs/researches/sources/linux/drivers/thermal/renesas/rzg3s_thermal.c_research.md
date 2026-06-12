# Research: sources/linux/drivers/thermal/renesas/rzg3s_thermal.c

## Purpose
Implements the Renesas RZ/G3S TSU thermal driver. It controls the TSU mode registers, reads TSU data through an IIO ADC channel, applies hardware or fallback calibration, registers an OF thermal zone with mode control, and supports suspend/resume reset handling.

## Important APIs/data structures
- `struct rzg3s_thermal_priv` stores MMIO base, device, thermal zone, reset control, IIO channel, current thermal mode, and two calibration values.
- Thermal ops: `rzg3s_thermal_get_temp()` and `rzg3s_thermal_change_mode()`.
- Mode helper `rzg3s_thermal_set_mode()`.
- Calibration helper `rzg3s_thermal_read_calib()`.
- PM callbacks `rzg3s_thermal_suspend()` and `rzg3s_thermal_resume()`.

## Control flow
- Probe maps TSU MMIO, gets IIO channel `tsu`, gets/deasserts reset, enables runtime PM with autosuspend, reads calibration from OTP trim registers or defaults, registers thermal zone ID 0, and adds hwmon sysfs.
- Thermal mode starts disabled. `change_mode()` updates hardware only when the requested mode differs and stores the new mode.
- Enabling mode resumes the device, writes `TSU_SM_EN`, waits, then writes `TSU_SM_OE | TSU_SM_EN` and waits again. Disabling writes zero to `TSU_SM`.
- `get_temp()` returns `-EAGAIN` if disabled, otherwise reads eight raw IIO samples with required delays, averages them in milli-units, applies the calibration formula, and rounds to 500 mC.
- Suspend disables hardware mode and asserts reset; resume deasserts reset and restores the previously requested mode if it was not disabled.

## Dependencies
- Linux thermal OF, hwmon helper, runtime PM, reset, MMIO, IIO consumer API, bitfield helpers, and platform driver infrastructure.
- Kconfig requires `OF`, `IIO`, and `RZG2L_ADC`.
- Device-tree compatible: `renesas,r9a08g045-tsu`.

## Integration points
- The TSU data path is split: control/calibration registers are MMIO, while measured samples come through the `tsu` IIO channel.
- Thermal framework can enable/disable the sensor through `.change_mode`.
- Adds hwmon sysfs for userspace temperature visibility.

## Risks
- Temperature reads fail while disabled by design; thermal policy must enable the zone mode.
- Calibration fallback constants keep operation available but may reduce accuracy.
- The driver does not explicitly reject equal calibration values before division.
- IIO channel and ADC dependency are mandatory; missing DT wiring prevents probe.

## Test/build signals
- Build is controlled by `CONFIG_RZG3S_THERMAL`.
- Probe errors identify missing IIO channel, reset, runtime PM, calibration read, thermal-zone registration, or hwmon creation.
- Runtime validation includes mode toggling, IIO sample reads, rounded temperature output, and suspend/resume restoring enabled state.
