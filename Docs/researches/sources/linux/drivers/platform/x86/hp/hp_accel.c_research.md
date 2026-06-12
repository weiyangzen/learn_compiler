# Research: sources/linux/drivers/platform/x86/hp/hp_accel.c

## Purpose

`hp_accel.c` glues HP ACPI accelerometer devices to the shared LIS3LV02D accelerometer core and adds an HP disk-protection LED plus keyboard-bus filtering for HPQ6000 scan codes.

## Important APIs/Data Structures

- ACPI IDs `HPQ0004`, `HPQ6000`, and `HPQ6007` auto-bind the platform driver.
- `lis3lv02d_acpi_read()` and `lis3lv02d_acpi_write()` call ACPI methods `ALRD` and `ALWR`.
- DMI axis-conversion tables select per-model coordinate mapping.
- `struct delayed_led_classdev` defers LED brightness writes to workqueue context.
- `hp_accel_i8042_filter()` consumes accelerometer scan-code sequences on HPQ6000 devices.

## Control Flow

Probe stores the ACPI companion, hooks LIS3 core callbacks, reads optional IRQ, selects axis conversion through DMI or default mapping, initializes the LIS3 device, installs the i8042 filter for HPQ6000, initializes the delayed LED worker, and registers the `hp::hddprotect` LED. Remove reverses the filter, joystick, power, LED, work, and LIS3 sysfs setup. Suspend powers off the accelerometer and resume powers it back on.

## Dependencies

The file depends on ACPI, DMI, platform devices, the LIS3LV02D misc driver, LED class support, i8042/serio filtering, workqueues, and power management helpers.

## Integration Points

It integrates with the LIS3 core through the global `lis3_dev` callbacks and with userspace through LIS3 input/sysfs created by the core plus the `hp::hddprotect` LED. ACPI firmware provides register access through `ALRD`, `ALWR`, and `ALED`.

## Risks

Axis conversion is DMI-based and may be wrong on unlisted models. The i8042 filter is installed for HPQ6000 by device name substring and must not swallow unrelated keyboard bytes. LED ACPI writes ignore failures. Probe error unwinding must keep the LIS3 core, filter, LED, and workqueue state consistent.

## Test/Build Signals

Build requires the Kconfig-selected LIS3, LED, ACPI, and i8042 dependencies. Runtime validation includes ACPI binding, readable accelerometer data from the LIS3 core, correct axis orientation per model, no leaked HPQ6000 scan codes into keyboard input, LED registration and brightness writes, and suspend/resume power behavior.
