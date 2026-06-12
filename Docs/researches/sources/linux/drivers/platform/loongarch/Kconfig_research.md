# Research: sources/linux/drivers/platform/loongarch/Kconfig

## Purpose
This Kconfig file defines the LoongArch platform-specific driver menu and the generic Loongson-3 laptop driver option.

## Important APIs/Data Structures
The main symbols are `LOONGARCH_PLATFORM_DEVICES` and `LOONGSON_LAPTOP`. The laptop driver depends on ACPI EC, backlight class device support, input support, and `MACH_LOONGSON64`, and selects ACPI video and sparse keymap support.

## Control Flow
The platform menu defaults to enabled on LoongArch. `LOONGSON_LAPTOP` appears under that menu and defaults to enabled when dependencies are met.

## Dependencies
The menu depends on `LOONGARCH`. The laptop driver depends on ACPI EC, backlight, input, and Loongson64 machine support.

## Integration Points
The symbol controls inclusion of `loongson-laptop.o` in the adjacent Makefile. It integrates ACPI hotkey and backlight functionality for Loongson laptop/all-in-one systems.

## Risks
Default-enabling the laptop driver means dependency correctness matters for broad LoongArch builds. It selects ACPI video and sparse keymap because the implementation relies on those frameworks.

## Test/Build Signals
Build validation is `CONFIG_LOONGSON_LAPTOP=m/y` compiling `loongson-laptop.o`. Dependency tests should verify the option is unavailable without ACPI EC, backlight, input, or Loongson64 support.
