# Research: sources/linux/drivers/video/backlight/pwm_bl.c

## Purpose
This file implements the generic PWM backlight driver. It exposes a raw backlight device and drives a PWM duty cycle, optional regulator, and optional enable GPIO using either platform data or device-tree properties.

## Important APIs and Data Structures
`struct pwm_bl_data` holds the PWM device, backlight scale/levels, regulator, enable GPIO, delays, and optional platform callbacks (`notify`, `notify_after`, `exit`). `pwm_backlight_ops` provides `.update_status`.

Key helpers include `compute_duty_cycle()`, `pwm_backlight_power_on()`, `pwm_backlight_power_off()`, `pwm_backlight_parse_dt()`, `pwm_backlight_brightness_default()`, `pwm_backlight_is_linear()`, and `pwm_backlight_initial_power_state()`. Device-tree parsing supports `brightness-levels`, `default-brightness-level`, `num-interpolated-steps`, `post-pwm-on-delay-ms`, and `pwm-off-delay-ms`.

## Control Flow
Probe obtains platform data or parses DT, runs optional `init`, allocates state, requests the optional enable GPIO and regulator, acquires the PWM, initializes PWM state, prepares brightness levels, registers the backlight, determines initial power from observable hardware state, and calls `backlight_update_status()`.

Status updates get effective brightness via `backlight_get_brightness()`, allow board notification to adjust it, and then either program and enable the PWM followed by regulator/GPIO power-on or power off the GPIO/regulator and set duty cycle to zero. Suspend notifies brightness zero, powers off, disables the PWM for PM compatibility, and resume reapplies backlight state.

## Dependencies
The driver depends on the PWM framework, GPIO consumer API, regulator framework, backlight core, platform data from `<linux/pwm_backlight.h>`, and OF helpers when `CONFIG_OF` is enabled.

## Integration Points
The binding-compatible device is `pwm-backlight`. Display drivers usually reference this backlight via phandle; when the DT node has a phandle and hardware appears disabled, initial power remains off so the display owner can enable it later. Legacy board files can supply callbacks and static brightness tables.

## Risks
Duty-cycle math depends on `scale`, `period`, and optional lookup levels being valid. Boards without regulator or GPIO keep the PWM enabled at zero duty to guarantee inactive output, which is deliberate but power-sensitive. The source snapshot has a duplicated `&data->post_pwm_on_delay);` line in DT parsing, which is a build-breaking syntax anomaly if present in the compiled tree. Bad DT default brightness or nonmonotonic brightness tables can produce surprising scale or non-linear classification.

## Test and Build Signals
Build with PWM, backlight, optional GPIO/regulator, and OF combinations. Runtime tests should verify sysfs brightness changes, zero brightness shutdown, nonzero startup sequencing, suspend/resume, default table generation, interpolation, and initial disabled state when a phandle-controlled backlight starts off. Compiler output is an important signal because the observed duplicate line would fail normal C compilation.
