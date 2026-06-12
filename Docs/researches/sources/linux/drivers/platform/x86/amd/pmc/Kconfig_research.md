# Research: sources/linux/drivers/platform/x86/amd/pmc/Kconfig

## Purpose
This Kconfig file defines the AMD Power Management Controller driver and its optional MP2 Smart Trace Buffer support.

## Important APIs/Data Structures
The primary symbols are `AMD_PMC` and `AMD_MP2_STB`. `AMD_PMC` is the tristate SoC PMC driver used for S2Idle transactions and debugging. `AMD_MP2_STB` is a bool feature depending on `AMD_PMC` and defaulting to it.

## Control Flow
When `AMD_PMC` is enabled, the PMC Makefile builds the main driver. When `AMD_MP2_STB` is enabled, the MP2 previous-boot STB support is appended to the PMC composite object.

## Dependencies
`AMD_PMC` depends on ACPI, PCI, RTC class support, AMD node support, and suspend support, and it selects `SERIO` for keyboard-wakeup workaround handling. `AMD_MP2_STB` depends on the PMC driver.

## Integration Points
The symbols are consumed by `amd/pmc/Makefile`. The help text defines the module name `amd-pmc` and explains the S2Idle and STB debug roles.

## Risks
Incorrect dependencies could expose S2Idle firmware paths without the needed ACPI, PCI, RTC, or suspend infrastructure. Defaulting `AMD_MP2_STB` to `AMD_PMC` means MP2 code is compiled unless explicitly disabled.

## Test/Build Signals
Configuration tests should verify that `AMD_PMC` is hidden without required dependencies and that `AMD_MP2_STB` follows `AMD_PMC` by default. Build tests should confirm optional MP2 code is included only when the symbol is enabled.
