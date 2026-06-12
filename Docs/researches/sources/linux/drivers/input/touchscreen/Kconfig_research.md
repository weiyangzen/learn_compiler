# Research: sources/linux/drivers/input/touchscreen/Kconfig

## Purpose

This Kconfig file defines the touchscreen driver menu and the configuration symbols for a large set of serial, USB, I2C, SPI, platform, PMIC, MFD, and SoC touchscreen drivers.

## Important APIs/Data Structures

The top-level `menuconfig INPUT_TOUCHSCREEN` gates the submenu but does not directly build a driver. Individual symbols include `TOUCHSCREEN_88PM860X`, many controller-specific tristate drivers, shared hidden core symbols such as `TOUCHSCREEN_CYTTSP_CORE`, `TOUCHSCREEN_GOODIX_BERLIN_CORE`, and `TOUCHSCREEN_TSC200X_CORE`, plus bool feature symbols for composite USB touchscreen protocol variants.

Dependencies encode required buses and subsystems: examples include `I2C`, `SPI_MASTER`, `SERIO`, `MFD_*`, `GPIOLIB`, `OF`, `ACPI`, `REGMAP_*`, `IIO`, `HWMON`, `THERMAL`, `VIDEO_DEV`, and architecture or `COMPILE_TEST` gates.

## Control Flow

There is no runtime control flow. During configuration, enabling `INPUT_TOUCHSCREEN` displays the nested options. User-selected tristate options become built-in or module drivers, while selected hidden core symbols build shared support objects. Several composite USB sub-options default to `y` when `TOUCHSCREEN_USB_COMPOSITE` is enabled and are only prompt-visible for `EXPERT`.

## Dependencies

This file depends on global kernel Kconfig symbols for buses, MFD/PMIC providers, media, input, architecture support, and compile-test availability. It also coordinates with `drivers/input/touchscreen/Makefile`, which maps symbols to object files.

## Integration Points

Each symbol feeds the touchscreen Makefile and the broader input subsystem configuration. The help text documents supported hardware and module names. Some options select shared infrastructure, such as regmap backends or core touchscreen driver objects.

## Risks

With many hardware options, drift between Kconfig dependencies and source requirements is the major risk. Missing dependencies can cause build failures for randconfig; overly strict dependencies hide drivers from valid builds. Shared core symbols must remain selected by every bus-specific frontend that needs them. Module names in help text must stay aligned with Makefile output.

## Test/Build Signals

Build validation should include allmodconfig/randconfig-style coverage, especially for bus-specific options and hidden core selections. For this work item, `TOUCHSCREEN_88PM860X` must map to `88pm860x-ts.o`; helper objects in `drivers/input/touchscreen.c` and `touch-overlay.c` are outside this Kconfig file but are used by drivers selected here.
