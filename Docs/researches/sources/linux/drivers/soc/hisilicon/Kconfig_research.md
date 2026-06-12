# Research: sources/linux/drivers/soc/hisilicon/Kconfig

## Purpose
This Kconfig fragment defines the Hisilicon SoC driver menu and the Kunpeng HCCS support option.

## Important APIs and Data Structures
The main symbol is `CONFIG_KUNPENG_HCCS`, a tristate option. It depends on `ACPI`, `PCC`, and `ARM64 || COMPILE_TEST`, under a menu gated by `ARCH_HISI || COMPILE_TEST`.

## Control Flow
Kconfig exposes HCCS support only when the architecture or compile-test gate and its dependencies are met. Selecting module or built-in controls whether `kunpeng_hccs.o` is compiled.

## Dependencies
The option relies on ACPI Platform Communications Channel support and is intended for ARM64 Kunpeng systems, while allowing compile testing elsewhere.

## Integration Points
The Hisilicon Makefile consumes `CONFIG_KUNPENG_HCCS`; the C driver binds ACPI IDs for Kunpeng HCCS firmware interfaces.

## Risks
Missing ACPI or PCC support prevents the driver from being configured. Building under `COMPILE_TEST` may compile the code but cannot validate ACPI/PCC firmware behavior.

## Test and Build Signals
Configuration tests should verify tristate behavior and dependency enforcement. Build tests should compile `kunpeng_hccs.o` for ARM64 and compile-test configurations.
