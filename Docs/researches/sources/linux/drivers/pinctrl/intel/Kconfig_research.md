# Research: sources/linux/drivers/pinctrl/intel/Kconfig

## Purpose
This Kconfig file defines the main Intel pinctrl driver menu and platform selections. It gates Intel pinctrl support to ACPI/X86 systems or compile testing and exposes SoC/PCH-specific options that select the shared `PINCTRL_INTEL` library where appropriate.

## Important APIs/Data Structures
The central symbol is `PINCTRL_INTEL`, a tristate library selecting `PINMUX`, `PINCONF`, `GENERIC_PINCONF`, `GPIOLIB`, and `GPIOLIB_IRQCHIP`. User-visible symbols include `PINCTRL_BAYTRAIL`, `PINCTRL_CHERRYVIEW`, `PINCTRL_LYNXPOINT`, `PINCTRL_INTEL_PLATFORM`, `PINCTRL_ALDERLAKE`, `PINCTRL_BROXTON`, `PINCTRL_CANNONLAKE`, `PINCTRL_CEDARFORK`, and other Intel platform variants. The file sources `drivers/pinctrl/intel/Kconfig.tng` for Tangier-family platforms.

## Control Flow
Kconfig has declarative dependency flow: the menu is visible when `(ACPI && X86) || COMPILE_TEST` is true. Selecting a concrete SoC option pulls in `PINCTRL_INTEL` except for Tangier-family entries handled by `Kconfig.tng`. The selected symbols then drive object inclusion through the Intel pinctrl Makefile.

## Dependencies
The menu depends on ACPI/X86 or compile-test availability. Driver symbols depend on the common kernel pinctrl, pinmux, pinconf, generic pinconf, gpiolib, and irqchip infrastructure through selected symbols.

## Integration Points
This file integrates configuration with `drivers/pinctrl/intel/Makefile`, which maps each `CONFIG_PINCTRL_*` symbol to an object file. It also documents platform coverage in help text, giving users and build systems the expected SoC/PCH family for each driver.

## Risks
Incorrect `select` relationships can produce link failures or drivers without required GPIO/pinconf capabilities. Help text can drift from ACPI ID coverage in the corresponding C files. Broad `COMPILE_TEST` exposure helps build coverage but can surface dependency assumptions outside real ACPI/X86 systems.

## Test/Build Signals
Useful signals are `oldconfig`/`menuconfig` visibility, successful allmodconfig or compile-test builds, and object inclusion matching the selected symbols in `drivers/pinctrl/intel/Makefile`.
