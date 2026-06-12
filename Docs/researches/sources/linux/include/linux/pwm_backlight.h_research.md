# Research: sources/linux/include/linux/pwm_backlight.h

## Purpose
Defines platform data for the generic PWM backlight driver.

## Important APIs/Data Structures
`struct platform_pwm_backlight_data` stores brightness bounds/defaults, low-threshold brightness, PWM period, brightness levels, on/off delays, and optional init/notify/notify_after/exit callbacks.

## Control Flow
Board or platform code supplies the structure to the PWM backlight driver. The driver uses callbacks around brightness changes and applies configured delays around PWM transitions.

## Dependencies
Includes `linux/backlight.h` and references `struct device`.

## Integration Points
Legacy platform-device backlight registration and PWM consumer code use this platform data.

## Risks
Brightness level arrays and maximum/default values must be consistent. Callback failures or delays affect display power sequencing.

## Test/Build Signals
PWM backlight driver builds and platform-data probe tests, brightness changes, and suspend/resume sequencing validate this contract.
