# Research: sources/linux/drivers/platform/x86/hp/Kconfig

## Purpose

This Kconfig file defines the HP platform-driver submenu and four HP-specific x86 platform drivers: `HP_ACCEL`, `HP_WMI`, `TC1100_WMI`, and `HP_BIOSCFG`. It controls which HP modules are visible and buildable under `X86_PLATFORM_DRIVERS_HP`.

## Important APIs/Data Structures

- `menuconfig X86_PLATFORM_DRIVERS_HP` gates all HP x86 platform options and depends on `X86_PLATFORM_DEVICES`.
- `config HP_ACCEL` selects LIS3 accelerometer support and LED dependencies.
- `config HP_WMI` enables HP WMI hotkeys/extras and selects power supply, sparse keymap, platform profile, and hwmon support.
- `config TC1100_WMI` covers the 32-bit-only HP Compaq TC1100 WMI driver.
- `config HP_BIOSCFG` enables the firmware-attributes HP BIOS configuration driver and selects `NLS` and `FW_ATTR_CLASS`.

## Control Flow

The file contributes no runtime control flow. At configuration time, the outer menu must be enabled for the individual HP driver prompts to appear. Each option contributes dependency and select constraints that determine whether the corresponding Makefile objects can be built.

## Dependencies

Dependencies encode subsystem requirements: ACPI, WMI, input, rfkill compatibility, i8042/serio for HP accelerometer scan filtering, and firmware attributes for BIOS configuration. `TC1100_WMI` explicitly excludes `X86_64`.

## Integration Points

This file integrates with `sources/linux/drivers/platform/x86/hp/Makefile`, where these symbols map to module objects. It also integrates with wider kernel configuration through selected symbols such as `ACPI_PLATFORM_PROFILE`, `HWMON`, `FW_ATTR_CLASS`, and `SENSORS_LIS3LV02D`.

## Risks

Incorrect dependencies can expose drivers on builds that lack required subsystems or hide valid drivers. `default m` means modular builds may include broad HP support by default when dependencies are available, so dependency precision matters. Selects can force supporting subsystems into builds.

## Test/Build Signals

Configuration tests should verify that enabling `X86_PLATFORM_DRIVERS_HP` exposes all four prompts and that each symbol builds the expected module name. Build tests should cover combinations with `RFKILL=n`, `ACPI_WMI`, `INPUT`, and `FW_ATTR_CLASS` availability.
