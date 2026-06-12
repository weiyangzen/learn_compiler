# Research: sources/linux/drivers/macintosh/via-pmu-backlight.c

## Purpose
`via-pmu-backlight.c` registers a backlight class device backed by PMU commands on supported PowerBooks. It maps Linux framebuffer backlight levels to PMU brightness values and controls PMU backlight power.

## Important APIs/Data Structures
- `pmu_backlight_data` provides the backlight `.update_status` callback.
- `bl_curve[]` maps `FB_BACKLIGHT_LEVELS` to PMU hardware levels.
- `pmu_backlight_set_sleep()` suppresses or restores PMU backlight updates during suspend.
- `pmu_backlight_init()` performs model detection and backlight device registration.

## Control Flow
Init checks for PMU backlight support via OF/model helpers, registers `pmubl`, initializes the brightness curve, optionally reads an autosaved old-PowerBook value, sets initial brightness/power, and updates hardware. Update status sends PMU brightness and power commands when not sleeping; level zero powers the backlight off. Suspend support turns the backlight off and prevents normal updates until resume.

## Dependencies
It depends on PMU request/wait APIs, backlight core, OF model detection, framebuffer backlight constants, and optional PowerMac suspend hooks.

## Integration Points
The user-facing integration is the Linux backlight class device. It is called from `via-pmu.c` device init when `CONFIG_PMAC_BACKLIGHT` is enabled and coordinates sleep state through `pmu_backlight_set_sleep()`.

## Risks
PMU commands are issued while holding `pmu_backlight_lock`, so command completion must not recurse into the same lock path. The brightness curve is hardware/model-specific and inverted relative to simple linear expectations. Model detection has legacy special cases.

## Test/Build Signals
Build requires PMU and backlight support. Runtime signals include `PMU Backlight initialized (pmubl)`, a backlight device under sysfs, brightness changes reaching hardware, and suspend/resume not issuing PMU backlight commands while sleeping.
