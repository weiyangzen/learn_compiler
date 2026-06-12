# Research: sources/linux/drivers/input/misc/pwm-vibra.c

## Purpose
PWM vibrator force-feedback driver. It maps rumble effects to PWM duty cycle, optional direction PWM, optional enable GPIO, and a `vcc` regulator.

## Important APIs/Data Structures
`struct pwm_vibrator` stores the input device, enable GPIO, main PWM, optional direction PWM, regulator, work item, current rumble level, direction duty cycle, and regulator state. It uses memless force feedback via `input_ff_create_memless()` and `FF_RUMBLE`.

## Control Flow
Probe gets the regulator, optional enable GPIO, main PWM named `enable`, optional PWM named `direction`, initializes PWM outputs disabled, creates the input device, and registers a memless FF callback. The play callback selects strong magnitude, falling back to weak magnitude, then schedules work. The worker starts hardware when level is nonzero or stops it when zero. Start enables regulator, asserts GPIO, applies main PWM duty scaled by `0xffff`, and applies direction PWM duty if present. Close and suspend cancel work and stop the device; resume restarts if a nonzero level remains.

## Dependencies
Depends on PWM, regulator, optional GPIO descriptors, platform/OF properties, and input force-feedback infrastructure.

## Integration Points
Device tree supplies `compatible = "pwm-vibrator"`, PWM names, optional `direction-duty-cycle-ns`, `vcc`, and optional `enable` GPIO. Userspace sees a rumble-capable input device.

## Risks
If direction PWM programming fails after the main PWM starts, the main PWM is disabled but regulator/GPIO cleanup relies on later stop paths. Magnitude maps directly to duty without motor-specific calibration. Direction support is fixed duty rather than effect-direction aware.

## Test/Build Signals
Build requires PWM, regulator, GPIO, and input FF. Runtime tests should create rumble effects at zero/weak/strong magnitudes, verify regulator/GPIO/PWM transitions, test optional direction PWM absence, and suspend/resume while vibrating.
