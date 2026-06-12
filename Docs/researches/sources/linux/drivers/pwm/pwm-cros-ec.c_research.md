# Research: sources/linux/drivers/pwm/pwm-cros-ec.c

## Purpose
This driver exposes PWM channels controlled by the ChromeOS Embedded Controller to the host kernel. It maps PWM state to EC `GET_DUTY` and `SET_DUTY` host commands.

## Important APIs/Data Structures
- `struct cros_ec_pwm_device` stores the EC pointer and whether device-tree PWM type indices are used.
- `cros_ec_dt_type_to_pwm_type()` maps binding indices to EC PWM type constants.
- `cros_ec_pwm_set_duty()` and `cros_ec_pwm_get_duty()` marshal EC command payloads.
- `cros_ec_num_pwms()` probes generic channel count by reading duties until invalid-parameter response.

## Control Flow
Probe gets the parent EC device, decides between generic-index mode and typed PWM mode from compatible string, determines channel count, allocates a chip, initializes each channel's fixed period to `EC_PWM_MAX_DUTY`, and registers it. Apply rejects period changes and inverted polarity, maps disabled state to duty zero, and sends `EC_CMD_PWM_SET_DUTY`. Get-state reads duty and reports enabled if duty is nonzero.

## Dependencies
The driver depends on the ChromeOS EC protocol layer, EC command definitions, OF matching, platform devices, and the PWM core.

## Integration Points
It binds to `google,cros-ec-pwm` and `google,cros-ec-pwm-type`. The special one-cell binding is accommodated by pre-filling `pwm->args.period`, because default OF PWM translation will not provide it.

## Risks
The EC has no separate enable concept, so duty zero means disabled. The period is fixed to `EC_PWM_MAX_DUTY`, not a nanosecond hardware period. Generic channel count probing depends on EC error-code behavior. Invalid typed indices fail with `-EINVAL`.

## Test/Build Signals
Build requires `CONFIG_PWM_CROS_EC` and `CROS_EC`. Runtime tests should cover both compatible modes, generic channel probing, fixed-period rejection, duty zero disable, EC command errors, and initial state readback.
