# Research: sources/linux/drivers/platform/x86/dell/Kconfig

## Purpose
This Kconfig file defines the Dell x86 platform-driver submenu and the build-time feature switches for Alienware WMI, Dell SMBIOS, laptop extras, radio-button handling, freefall sensors, UART backlight, WMI hotkeys, WMI sensors, LED support, and WMI-based system management.

## Important APIs/Data Structures
The important “data structures” here are Kconfig symbols and dependency relationships. `X86_PLATFORM_DRIVERS_DELL` gates the whole submenu. `ALIENWARE_WMI` has optional built-in components `ALIENWARE_WMI_LEGACY` and `ALIENWARE_WMI_WMAX`. `DELL_SMBIOS` is the shared calling-interface module, with optional `DELL_SMBIOS_WMI` and `DELL_SMBIOS_SMM` backends. `DELL_LAPTOP` and `DELL_PC` depend on `DELL_SMBIOS`, while `DELL_SMBIOS_SMM` depends on `DCDBAS`.

## Control Flow
Kconfig selection controls which object files the Makefile can include. The file uses `depends on X || X=n` patterns to prevent built-in code from depending on modular backends. It also uses `select` for supporting infrastructure, such as `ACPI_PLATFORM_PROFILE`, `POWER_SUPPLY`, `LEDS_CLASS`, `NEW_LEDS`, `DELL_WMI_DESCRIPTOR`, and `INPUT_SPARSEKMAP`.

## Dependencies
The main dependencies are ACPI, ACPI_WMI, DMI, input, rfkill, hwmon, I2C, backlight, ACPI battery/video, DCDBAS, and Dell SMBIOS. Some features default to modules, while helper symbols like `DELL_WMI_DESCRIPTOR` are hidden tristates.

## Integration Points
This file is consumed by Kbuild and configuration tools. It determines which drivers are offered to users and which cross-module APIs can be expected by implementation files such as `dell-laptop.c`, `dell-pc.c`, `dell-smbios-base.c`, and the Alienware WMI components.

## Risks
Incorrect dependency shape can create link failures, missing runtime backends, or unavailable subsystem APIs. The `DELL_SMBIOS` help text warns that at least one backend is needed; configurations with the base but no backend can build but cannot service calls.

## Test/Build Signals
Useful build checks include allmodconfig coverage, built-in versus module combinations for `DELL_SMBIOS` with WMI/SMM, and configurations where ACPI_WMI or DCDBAS are disabled. Runtime smoke tests should verify modules load only when their required platform interfaces exist.
