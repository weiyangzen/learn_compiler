# Research: sources/linux/drivers/hwmon/gpd-fan.c

## Purpose

This platform hwmon driver exposes fan speed and PWM control for selected GPD handheld and laptop devices whose embedded controllers are accessed through legacy I/O ports. It supports model-specific EC offsets, PWM ranges, and manual/automatic control behavior.

## Important APIs/Data Structures

- `struct gpd_fan_drvdata` describes each board: model name, board enum, EC address/data ports, RPM register, PWM register, manual-control register, and PWM maximum.
- Global `gpd_driver_priv` stores selected board data, current `pwm_enable` mode, and cached PWM value.
- `enum FAN_PWM_ENABLE` maps hwmon `pwm1_enable` values to disabled, manual, and automatic modes.
- `gpd_ecram_read()` and `gpd_ecram_write()` implement EC index/data I/O via `outb()` and `inb()`.

## Control Flow

- `gpd_fan_init()` chooses board data from the `gpd_fan_board` module parameter or DMI table, initializes private state to automatic/max PWM, and creates a bundled platform device with the correct I/O resource.
- `gpd_fan_probe()` requests the I/O region, registers the generated hwmon device, and performs board-specific EC initialization.
- hwmon reads dispatch to `gpd_read_rpm()`, `gpd_read_pwm()`, or cached enable state. Board-specific functions adjust Win Max 2 PWM controller bytes and Duo dual PWM writes.
- hwmon writes validate values, update cached state, switch EC manual/automatic mode, and write scaled PWM only when manual mode is active.
- `gpd_fan_remove()` restores automatic control before unregistering.

## Dependencies

- DMI matching for supported GPD product names and board versions.
- Raw I/O port access through `outb()` and `inb()`.
- platform device/resource APIs and `devm_request_region()`.
- hwmon generated attributes for one fan input and one PWM control.

## Integration Points

- User-facing hwmon name is `gpdfan`; attributes are `fan1_input`, `pwm1`, and `pwm1_enable`.
- DMI entries map multiple GPD product strings to the Win Mini, Win 4, Win Max 2, Duo, or Micro PC 2 EC layout.
- The module parameter `gpd_fan_board` can force board data by string such as `win_mini`, `win4`, `wm2`, or `mpc2`.
- `platform_create_bundle()` binds the resource and driver probe in module init.

## Risks

- EC access is global and not protected by a lock in this file; concurrent hwmon reads/writes can interleave port operations.
- Wrong DMI or module-parameter selection writes to board-specific EC offsets and can produce unsafe fan behavior.
- Switching to manual mode first sets cached PWM to 255 for safety; callers expecting previous duty retention will not get it.
- Automatic mode returns `-EOPNOTSUPP` for `pwm1` reads on some boards because the driver cannot derive firmware-selected duty.

## Test/Build Signals

- Build should resolve DMI, platform, hwmon, and I/O port helpers.
- Probe requires a matching DMI entry or valid `gpd_fan_board` parameter and an available I/O region.
- Runtime tests should verify `pwm1_enable` transitions restore automatic mode on remove and enforce `-EPERM` for PWM writes outside manual mode.
- Board-specific tests should verify RPM register ordering, PWM scaling to each `pwm_max`, and Duo's two-register PWM update.
