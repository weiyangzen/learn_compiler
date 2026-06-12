# Research: sources/linux/drivers/platform/x86/lenovo/Kconfig

## Purpose
This Kconfig fragment defines Lenovo platform/x86 driver options for IdeaPad, ThinkPad, Yoga Book, and Lenovo WMI support modules.

## Important APIs/data structures
Primary symbols include `IDEAPAD_LAPTOP`, `THINKPAD_ACPI`, `THINKPAD_LMI`, `LENOVO_WMI_HOTKEY_UTILITIES`, `LENOVO_WMI_CAMERA`, `LENOVO_YMC`, `YOGABOOK`, `YT2_1380`, and internal helper symbols such as `LENOVO_WMI_CAPDATA`, `LENOVO_WMI_EVENTS`, `LENOVO_WMI_HELPERS`, `LENOVO_WMI_GAMEZONE`, and `LENOVO_WMI_TUNING`.

## Control flow
Kconfig dependency expressions decide which Lenovo drivers can be built. Several options select or imply shared subsystems such as input sparse keymaps, LED class, platform profile, privacy screen, hwmon, NVRAM, and WMI helpers.

## Dependencies
The entries depend on ACPI, ACPI EC/battery/video, ACPI WMI, DMI, RFKILL, INPUT, I2C, DRM, SERIO_I8042, backlight, and ALSA for optional ThinkPad audio support.

## Integration points
The sibling Makefile consumes these symbols to build direct modules and `lenovo-*` prefixed WMI helper modules. `LENOVO_YMC` depends on `IDEAPAD_LAPTOP`, matching the notifier interface in `ideapad-laptop.h`.

## Risks
Dependency combinations can silently hide drivers if a subsystem is disabled. Some ThinkPad options intentionally expose unsafe or debug-only functionality and are gated by separate bools with warning help text.

## Test/build signals
Build signals are successful menu visibility and module object creation for selected symbols. For example, enabling `IDEAPAD_LAPTOP` should build `ideapad-laptop.o`, and enabling Lenovo WMI helpers should produce prefixed `lenovo-*` modules through the Makefile.
