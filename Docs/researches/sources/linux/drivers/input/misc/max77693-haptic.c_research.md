# Research: sources/linux/drivers/input/misc/max77693-haptic.c

## Purpose
`max77693-haptic.c` is a force-feedback haptic driver for MAX77693, MAX77705, and MAX77843 PMIC variants. It exposes a memless rumble input device and controls PWM, regulator power, and PMIC haptic registers.

## Important APIs/Data Structures
`struct max77693_haptic` holds variant type, PMIC and haptic regmaps, input device, PWM device, motor regulator, enabled and suspend state, current magnitude, computed PWM duty, motor type, pulse mode, and work item. Variant-specific register programming is handled in `max77693_haptic_configure()`, while `max77843_haptic_bias()` and `max77693_haptic_lowsys()` cover special MAX77843 and MAX77693 requirements.

## Control Flow
Probe gets MFD state from the parent, selects the haptic regmap based on variant, initializes work, obtains PWM and `haptic` regulator, creates an input FF rumble device, and registers input. Opening enables MAX77843 bias if needed and enables the regulator. Playing an effect picks strong magnitude or weak magnitude, computes PWM duty from PWM period and 16-bit magnitude, and schedules work. Work disables on zero magnitude, updates duty while enabled, or enables the device by applying PWM, low-system configuration, and haptic config. Close cancels work, disables haptics, disables regulator, and clears bias. Suspend disables and remembers active state; resume re-enables if it had been active.

## Dependencies
The driver depends on MAX77693-family MFD headers/regmaps, PWM, regulator, input force-feedback memless support, workqueues, platform device matching, and OF/platform IDs.

## Integration Points
It integrates with userspace through `EV_FF/FF_RUMBLE`, with board power through a regulator named `haptic`, with board timing through the PWM provider, and with PMIC variant-specific MFD data. OF compatibles cover `maxim,max77693-haptic`, `maxim,max77705-haptic`, and `maxim,max77843-haptic`.

## Risks
The PWM duty calculation assumes a valid PWM period from the provider. Error handling in enable/disable can leave the PMIC configured if later steps fail, although rollback is attempted. Open must run before effects so regulator and bias are active. Variant register differences are concentrated in switch statements; unsupported or mismatched parent type fails probe.

## Test/Build Signals
Build should include PWM, regulator, input FF, and MAX77693-family MFD support. Runtime tests should verify input FF creation, regulator enable/disable on open/close, PWM duty changes with strong and weak rumble magnitudes, variant-specific register writes, suspend/resume restoration, and no active motor after close or zero-magnitude effect.
