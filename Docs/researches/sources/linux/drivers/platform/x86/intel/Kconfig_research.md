# Research: sources/linux/drivers/platform/x86/intel/Kconfig

## Purpose
This Kconfig file is the Intel platform-x86 menu entry point. It sources Intel subdirectory Kconfig files and declares the top-level configuration symbols for Intel HID/input, PMIC, PMC, TPMI, VSEC, and miscellaneous platform drivers.

## Important APIs/Data Structures
The important "APIs" are Kconfig symbols such as `INTEL_HID_EVENT`, `INTEL_EHL_PSE_IO`, `INTEL_INT0002_VGPIO`, `INTEL_CHTWC_INT33FE`, `INTEL_ISHTP_ECLITE`, `INTEL_TPMI`, `INTEL_PLR_TPMI`, and `INTEL_VSEC`. The `source` statements pull in `atomisp2`, `ifs`, `int1092`, `int3472`, `pmc`, `pmt`, `speed_select_if`, `telemetry`, `wmi`, and `uncore-frequency` configuration.

## Control Flow
Kconfig evaluation starts by importing submenus, then exposes individual tristate or bool options. Dependency clauses constrain visibility and module choices; `select` clauses enable required infrastructure such as `INPUT_SPARSEKMAP`, `AUXILIARY_BUS`, `GPIOLIB_IRQCHIP`, and `INTEL_TPMI_POWER_DOMAINS`.

## Dependencies
The entries tie platform drivers to ACPI, PCI, input, I2C, regulator, power-supply, PMIC MFD, x86-64, and VSEC infrastructure. Several dependencies encode module-linkage constraints, notably the Cherry Trail INT33FE Type-C pseudo-device requiring compatible charger, xHCI role-switch, and PI3USB30532 mux build modes.

## Integration Points
Symbols here are consumed by `drivers/platform/x86/intel/Makefile` to decide which objects and subdirectories to build. Help text documents resulting module names such as `intel_hid`, `intel_ehl_pse_io`, `intel_int0002_vgpio`, `intel_bytcrc_pwrsrc`, `intel_ishtp_eclite`, `intel_vsec_tpmi`, and `intel_plr_tpmi`.

## Risks
Incorrect dependency expressions can expose drivers without required subsystem APIs or hide valid platform support. `select` can force hidden symbols on, so selected infrastructure must remain safe. Module-mode constraints around INT33FE are fragile because related charger and Type-C drivers must be available before pseudo devices bind.

## Test/Build Signals
Useful signals are Kconfig parsing without warnings, expected menu visibility under `drivers/platform/x86`, and successful allmodconfig or targeted builds for the symbols mapped in the sibling Makefile.
