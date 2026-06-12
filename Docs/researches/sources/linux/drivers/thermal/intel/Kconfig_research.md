# Research: sources/linux/drivers/thermal/intel/Kconfig

## Purpose
This Kconfig file defines Intel thermal feature symbols and pulls in the ACPI INT340x thermal submenu. It controls Intel power clamp, package temperature, SoC DTS, Quark DTS, PMIC/PCH/TCC/HFI, and INT340x driver availability.

## Important APIs/Data Structures
The important symbols include `INTEL_POWERCLAMP`, `X86_THERMAL_VECTOR`, `INTEL_TCC`, `X86_PKG_TEMP_THERMAL`, `INTEL_SOC_DTS_IOSF_CORE`, `INTEL_SOC_DTS_THERMAL`, `INTEL_QUARK_DTS_THERMAL`, `INTEL_BXT_PMIC_THERMAL`, `INTEL_PCH_THERMAL`, `INTEL_TCC_COOLING`, and `INTEL_HFI_THERMAL`.

## Control Flow
Kconfig dependency evaluation determines which driver prompts appear. `source "drivers/thermal/intel/int340x_thermal/Kconfig"` includes the ACPI INT340x configuration block. Several symbols select shared support such as `INTEL_TCC`, `THERMAL_NETLINK`, `IOSF_MBI`, or `REGMAP`.

## Dependencies
Dependencies are mostly x86, Intel CPU support, ACPI, PCI, NET, CPU idle, local APIC, Quark, PMIC, and powercap related.

## Integration Points
The symbols are consumed by `sources/linux/drivers/thermal/intel/Makefile` and by subdirectory Makefiles. The included INT340x Kconfig defines additional symbols used for ACPI thermal relationships and display thermal support.

## Risks
Incorrect `select` chains can force helper code without required architecture support. Missing `NET` or ACPI dependencies would break thermal netlink or ACPI-bound drivers. The include path must match the kernel tree layout.

## Test/Build Signals
Signals include prompt visibility under x86 configs, successful `olddefconfig`, and object inclusion that matches the Intel Makefile for selected symbols.
