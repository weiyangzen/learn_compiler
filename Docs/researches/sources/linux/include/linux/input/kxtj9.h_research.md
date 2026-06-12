# Research: sources/linux/include/linux/input/kxtj9.h

## Purpose
Defines platform data for the KXTJ9 accelerometer input driver.

## Important APIs/Data Structures
`KXTJ9_I2C_ADDR` and `struct kxtj9_platform_data` describe axis mapping, negation, g range, data rate, poll interval bounds, and init/exit/power callbacks.

Structures: `struct kxtj9_platform_data`.
Representative macros/constants: `__KXTJ9_H__`, `KXTJ9_I2C_ADDR`.
Representative prototypes/inlines: `int (*init)(void);`; `void (*exit)(void);`; `int (*power_on)(void);`; `int (*power_off)(void);`.

## Control Flow
Probe validates platform data, powers the device, configures range/rate, maps axes, and reports acceleration via input polling or interrupts.

## Dependencies
- No direct `#include` dependencies beyond the enclosing kernel include context are present in this header.

## Integration Points
Used by KXTJ9 I2C input driver and board files.

## Risks
Axis maps and negation flags are board-orientation sensitive. Bad callback ordering can leave the sensor powered incorrectly.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For input headers, useful runtime signals are correct evdev capability bits, key/axis ranges, and suspend/resume or wakeup behavior on affected drivers.
